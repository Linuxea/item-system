# item-system 架构分析

> 生成时间：2026-11-29 ｜ 对应需求：分析架构（没有指定范围，本次覆盖全部 7 个包和 example）｜ 代码版本：`02cf24f` ｜ 范围：分层与依赖、核心抽象、六条主链路、架构评价

可信度标记：✅ 已确认（代码里直接看到）　🔶 推断（读代码推出来，没有写测试复现）　❓ 待确认（需要问人）

## 0. 先说结论

item-system 是一个背包引擎。它只认一种表达方式：一个道具有什么能力，由它实现了哪些接口决定。
引擎（`engine` 包）不认识任何一款具体道具，只在需要分支的地方问一句类型断言，比如 `it.(item.Usable)`。

这套设计有三条主张都站得住，而且有代码和测试撑着：依赖方向严格单向、道具原型不可变、使用时先扣减后执行。

但是沿着「并发」和「接真实存储」这两个方向往下读，发现了三个比较大的洞：

1. **穿戴时的槽位容量校验有竞态。** 两个不同的实例可以同时挤进容量为 1 的槽位（🔶，见 6.2 的 R1）。
2. **使用失败后的退款会被无关的并发操作打挂。** 退款走的是乐观锁，别人一改版本号，退款就失败，玩家的道具就丢了（🔶，R2）。
3. **存储端口没有事务边界。** README 说实现 `InstanceStore` 就能接真实存储，但降级链是「先建新、再删旧」两步，中间崩一次，下次扫描会再降一次，玩家多拿一份（🔶，R3）。

除此之外还有一处联动逻辑疑似过度：解除任意一种关系，默认会把 CP 戒指也卸掉（🔶，R4）。

当前仓库状态：`go vet` 通过，22 个测试在 `-race` 下全部通过，`gofmt -l` 无输出，分析开始时工作区干净（现在只多出本文档）。

## 1. 一句话定位

游戏后端里的道具子系统：给玩家发道具、用道具、穿道具、处理到期，再把这些穿戴状态聚合成一份展示快照。
它是一个库，不是一个服务。全仓库没有 HTTP 路由、消息消费者或定时任务，唯一的「入口」是 `engine.Engine` 和 `relation.Service` 上的几个导出方法，以及演示程序 `example/main.go`。

涉及的角色：

- **调用方**（游戏服务器里的其他模块）：调 `Grant` / `Use` / `Equip` / `BuildProfile` / `RunExpiry`。
- **道具**（`items` 包里的 13 个 struct）：只回答「用了会怎样」「能不能穿」「给什么属性」。
- **引擎**（`engine` 包）：管所有道具共有的状态，也就是数量、绑定、穿戴、时效、乐观锁。
- **外部端口**（`port` 包里的 6 个接口加 1 个函数类型）：用户服务、账本、等级、广播、发放器、关系查询。真实项目里是 RPC 客户端，本库里由 `memory` 包提供替身。

## 2. 分层与依赖方向

```mermaid
flowchart TB
    EX[example<br/>端到端演示] --> MEM
    MEM[memory<br/>组合根 + 内存适配器 + 测试]
    MEM --> ENG[engine<br/>通用引擎]
    MEM --> IT[items<br/>13 款道具 + 片段 + 道具册]
    MEM --> REL[relation<br/>双主体关系]
    IT --> ITEM[item<br/>核心词汇：接口 + Instance]
    IT --> PORT[port<br/>外部依赖端口]
    ENG --> ITEM
    ENG --> EV[event<br/>领域事件]
    REL --> ITEM
    REL --> EV
```

依赖方向我用 `go list -deps` 逐包验证过，结果和 README、AGENTS.md 说的一致（✅）：

| 包 | 直接依赖的本仓库包 | 说明 |
|---|---|---|
| `item` | 无 | 核心词汇，谁都不依赖 |
| `port` | 无 | 端口声明，谁都不依赖 |
| `event` | 无 | 事件定义，谁都不依赖 |
| `items` | `item`、`port` | 道具只认识核心词汇和自己的端口 |
| `engine` | `item`、`event` | **不含 `items`**，AGENTS.md 的硬规则成立 |
| `relation` | `item`、`event` | 不含 `engine`，靠结构化接口 `Unequipper` 解耦 |
| `memory` | 全部 | 唯一一处「全量依赖」 |

这个图里最值得注意的一条边是 `relation → item`，而不是 `relation → engine`。关系服务解除关系后要卸下道具，但它没有 import 引擎，而是在 `relation/relation.go:75-77` 自己声明了一个只有 `UnequipSlot` 方法的接口。`*engine.Engine` 恰好有这个方法，所以在装配点直接注入，两个包互不认识。

## 3. 核心抽象

### 3.1 术语表

| 术语 | 含义 | 代码里的名字 | 证据 |
|---|---|---|---|
| 原型 | 全服共享的一份道具定义，只读。注册表里存的就是它 | `item.Item` 的实现，`items.Catalog` 返回 | `item/instance.go:50-54` |
| 实例 | 玩家持有的那一份，所有会变的状态都在这里 | `item.Instance` | `item/instance.go:9-33` |
| 能力 | 道具实现了某个可选接口，就有这项能力 | `item.Usable` 等 10 个接口 | `item/item.go:28-91` |
| 片段 | 可嵌入的小 struct，嵌进去就自动获得一项能力 | `identity` `display` `wearable` `timed` `levelGate` `relationGate` `stack` | `items/fragments.go:18-120` |
| 乐观锁（CAS） | 写回时带上读到的版本号，对不上就说明有人改过 | `Instance.Version`、`InstanceStore.Update(inst, expected)` | `item/instance.go:31-32`、`engine/engine.go:31-32` |
| 幂等键 | 同一个键的重复请求只成功一次 | `GrantRequest.IdempotencyKey`、`IdempotencyStore` | `engine/grant.go:21-22`、`engine/engine.go:38-43` |
| Bind（参数） | 复制原型、填入玩家输入、校验，返回一个副本 | `item.Parameterized.Bind` | `item/item.go:41-43` |
| Bind（关系） | 建立一段关系 | `relation.Service.Bind` | `relation/relation.go:146` |
| Bind（注入） | 装配完成后把引擎回注进空壳 | `LateGranter.Bind`、`Service.BindUnequipper` | `engine/use.go:159`、`relation/relation.go:129` |

同一个词 `Bind` 在这个小仓库里有三种意思。读代码时先看它在哪个包，再理解它在做什么。

### 3.2 实例的状态机

实例没有显式的 `status` 字段。它的状态由三个布尔量和一个数量隐式决定：`Equipped`、`ExpiryHandled`、`Bound`，以及 `Count` 是否为 0（为 0 时实例会被删掉）。

```mermaid
stateDiagram-v2
    [*] --> 在背包: Grant 新建
    在背包 --> 穿戴中: Equip
    穿戴中 --> 在背包: Unequip / 关系解除联动
    在背包 --> 到期已处置: ExpireUnequip（标记 ExpiryHandled）
    穿戴中 --> 到期已处置: ExpireUnequip（先卸下再标记）
    在背包 --> [*]: 用完 / ExpireRemove
    穿戴中 --> [*]: ExpireRemove（先卸下再删）
    在背包 --> [*]: ExpireDowngrade（删旧建新，新实例回到在背包）
```

| 从 | 到 | 触发 | 条件 | 代码位置 | 可信度 |
|---|---|---|---|---|---|
| （无） | 在背包 | `Grant` | 道具可堆叠且无时效时先尝试合并 | `engine/grant.go:43-102` | ✅ |
| 在背包 | 穿戴中 | `Equip` | 是 `Equippable`、`CanEquip` 通过、槽位未满、CAS 成功 | `engine/equip.go:16-63` | ✅ |
| 穿戴中 | 在背包 | `Unequip` / `UnequipSlot` | CAS 成功 | `engine/equip.go:66-114` | ✅ |
| 在背包 | 删除 | `Use` 用完 | `Count` 归零后 `Delete` | `engine/use.go:129-133` | ✅ |
| 任意 | 到期已处置 | `RunExpiry` + `ExpireUnequip` | 已过期且 `ExpiryHandled` 为假 | `engine/expire.go:79-88` | ✅ |
| 任意 | 删除 | `RunExpiry` + `ExpireRemove` | 同上 | `engine/expire.go:97-104` | ✅ |
| 任意 | 新实例 | `RunExpiry` + `ExpireDowngrade` | 同时实现 `Downgradable` | `engine/expire.go:108-149` | ✅ |

### 3.3 十个能力接口，引擎在哪里问

README 的标题写的是「八种能力」，但 `item/item.go` 里实际有 10 个能力接口。下表以代码为准（✅）。

| 能力接口 | 道具要实现 | 引擎在哪里问 | 内置道具里有谁 |
|---|---|---|---|
| `Usable` | `Use` / `ConsumePerUse` | `engine/use.go:65` | 改名卡、飘屏卡、货币包、宝箱 |
| `Parameterized` | `Bind` | `engine/use.go:72` | 改名卡、飘屏卡 |
| `Stackable` | `MaxStack` | `engine/grant.go:72` | 四种消耗品 |
| `Equippable` | `Slot` / `Capacity` | `engine/equip.go:33`；另三处经 `item.SlotOf` | 九种穿戴类道具 |
| `Conditional` | `CanEquip` | `engine/equip.go:39` | 座驾、关系卡、CP 戒指 |
| `Passive` | `Modifiers` | `engine/profile.go:115` | 座驾、头饰、气泡、VIP、关系卡、CP 戒指 |
| `Expirable` | `Duration` / `OnExpire` | `engine/grant.go:59`；`engine/expire.go:58,116` | 座驾、头饰、铭牌、头像框、VIP、关系卡 |
| `Downgradable` | `DowngradeTo` | `engine/expire.go:91` | VIP |
| `Bindable` | `BindOnGrant` | `engine/grant.go:66`；`engine/expire.go:121` | CP 戒指 |
| `Displayable` | `Priority` / `Rarity` | 引擎里没有直接断言，走 `item/instance.go:83-96` 的两个辅助函数 | 除改名卡、货币包外全部 |

`items/capabilities.go:14-120` 是这张表的另一半：每个道具类型用 `var _ item.X = (*T)(nil)` 把自己的能力列一遍。它的作用是让「这个道具应该有哪些能力」变成编译器能检查的声明，而不是靠人记。

### 3.4 参数为什么是 struct 字段

以改名卡为例（`items/consumables.go:34-77`）：

- `NewName` 是公开字段，带 `json:"new_name"` 标签。玩家输入的 JSON 直接解进这个字段。
- `users` 是私有字段，构造时注入，`Bind` 做 `bound := *c` 时跟着副本一起带过去。
- 校验（长度 2 到 16 个字）写在 `Bind` 里。引擎在 `use.go:72-78` 调它，这时候还没有扣任何东西。

这个结构的好处是编译器能帮忙：`Use` 的签名里没有 `map[string]any`，少传或传错参数在 `Bind` 里就报错，而且是道具自己的文件里报。

## 4. 主链路

### 4.1 使用：先扣减，后执行

这是整个系统里最关键的一条链路，也是设计文档着墨最多的地方。

```mermaid
sequenceDiagram
    actor 调用方
    participant E as engine.Use
    participant S as InstanceStore
    participant I as 道具原型
    participant P as 外部端口
    调用方->>E: UseRequest
    E->>S: Get(instance)，校验归属和是否过期
    E->>I: Bind(params)，只有 Parameterized 道具才调
    I-->>E: 填好参数的副本，或者 ErrMissingParam
    E->>E: 数量校验，然后抢占幂等键
    E->>S: Update，CAS 预扣
    E->>P: usable.Use()，循环 times 轮
    alt 某一轮执行失败
        E->>S: Update，CAS 退款
    end
    E->>S: Delete，仅当 Count 归零
    E-->>调用方: UseResult
```

步骤说明：

1. 读实例并校验归属（`engine/use.go:54-57`）。过期的实例直接拒绝（`use.go:58-60`）。
2. 断言 `Usable`，不是就返回 `ErrNotUsable`（`use.go:65-68`）。
3. 如果道具是 `Parameterized`，调 `Bind` 拿到副本。参数不合法在这里失败，零副作用（`use.go:72-78`）。
4. 算出总消耗并校验数量，然后抢占幂等键（`use.go:80-88`）。
5. **CAS 预扣**。这一步是并发闸门：两个请求同时用最后一张卡，只有一个能改成功（`use.go:91-99`）。
6. 逐轮执行 `Use`，记下跑完了几轮（`use.go:102-110`）。
7. 没跑成的份额用一次 CAS 加回去（`use.go:113-122`）。这一段的隐患见 6.2 的 R2。
8. 全部用完就删实例，发 `item.consumed` 事件（`use.go:129-138`）。

分支和异常（不展开）：

- 一轮都没跑成：释放幂等键，返回执行错误（`use.go:123-126`）。
- 退款本身失败：返回「使用失败且回滚失败」，设计上要求人工介入（`use.go:118-121`）。
- 部分成功：同时返回结果和错误（`use.go:138`），见 R7。

`TestConcurrentUseDeductsExactlyOnce`（`memory/grant_use_test.go:186-219`）用 8 个 goroutine 抢一张改名卡，断言恰好 1 个成功。这条测试只覆盖了「闸门生效」这一半，第 7 步的退款路径没有任何测试（✅）。

### 4.2 穿戴

```mermaid
sequenceDiagram
    actor 调用方
    participant E as engine.Equip
    participant S as InstanceStore
    participant I as 道具原型
    participant P as 等级 / 关系端口
    调用方->>E: Equip(owner, instanceID)
    E->>S: Get，校验归属和是否过期
    E->>E: 断言 Equippable，拿到槽位和容量
    E->>I: CanEquip(owner)，只有 Conditional 道具才调
    I->>P: LevelOf 或 HasActive
    E->>S: ListByOwner，数这个槽位已经穿了几件
    E->>S: Update，CAS 写入 Equipped=true
    E-->>调用方: nil，或 ErrSlotFull / ErrConditionNotMet
```

步骤说明：

1. 已经穿戴的直接返回 nil，这是幂等设计（`engine/equip.go:21-23`）。
2. 断言 `Equippable`（`equip.go:33-36`），再让道具自己判断前置条件（`equip.go:39-43`）。引擎不知道「等级」和「关系」是什么，它只调一个 `CanEquip`。
3. 列出玩家全部实例，数同一个槽位里已经穿戴的件数（`equip.go:45-51`，实现在 `equip.go:117-136`）。
4. CAS 写入这一个实例（`equip.go:53-59`）。

第 3 步和第 4 步之间没有互斥，这是 R1 的来源。

### 4.3 发放

入口在 `engine/grant.go:43-102`，顺序是：校验数量 → 查原型 → 抢幂等键 → 算到期时间和绑定状态 → 尝试合并进已有的格子 → 合不了就新建实例 → 发事件。

两个值得知道的细节：

- **有时效的道具永远不合并**（`grant.go:72`）。原因是每份的到期时刻各不相同，合并会让其中一份的时效凭空变长或变短。
- **合并时版本冲突就换下一格试**（`grant.go:123-124`），其他错误直接上报。

### 4.4 到期扫描与降级链

`RunExpiry`（`engine/expire.go:46-67`）靠外部主动调用，库里没有定时器。三种处置策略由道具自己声明。

```mermaid
flowchart LR
    A[RunExpiry<br/>ListExpiredBefore] --> B{正在穿戴?}
    B -- 是 --> C[先卸下]
    B -- 否 --> D
    C --> D{OnExpire 策略}
    D -- remove --> E[Delete]
    D -- unequip --> F[标记 ExpiryHandled]
    D -- downgrade --> G[按目标道具的时效<br/>新建一个实例] --> H[Delete 旧实例]
```

降级链的设计很巧：每款 VIP 只知道自己的下一档（`items/vip.go:31-45`），引擎在 `expire.go:108-149` 读 `DowngradeTo()`，按目标道具自己的时效重新计时。`vip_month → vip_week → vip_trial → 删除` 这条链没有任何一处集中保存。

但是这条链路的写操作有两步：先 `Create` 新实例（`expire.go:134-136`），再 `Delete` 旧实例（`expire.go:137-139`）。中间没有事务，这是 R3 的来源。

另外，三种策略都先卸下（`expire.go:71-76`），而降级新建的实例没有带上穿戴状态。所以月卡降到周卡之后，会员身份会从展示快照里消失，要玩家手动再穿一次（见 R8，❓ 是不是有意为之）。

### 4.5 关系解除的联动

```mermaid
sequenceDiagram
    actor 调用方
    participant R as relation.Service
    participant RR as relation.Repo
    participant E as engine.Engine
    participant B as EventBus
    调用方->>R: Dissolve(id, reason) 或 RunExpiry
    R->>RR: Get，置 Dissolved=true，Update（不带版本号）
    loop 对关系双方，各乘以配置的槽位
        R->>E: UnequipSlot(owner, slot)
        E->>E: 逐个 CAS 卸下，发 unequipped 事件
    end
    R->>B: relation.dissolved
```

关系是独立的聚合根（`relation/relation.go:1-6`），不是道具的一个字段。道具这边通过 `port.RelationChecker` 查询关系，关系那边解除时反过来调引擎卸道具。

两个方向上的耦合方式不一样，这个差异是 R4 的根源：

- 道具问关系时，问的是**关系类型**。CP 戒指的 `relationGate` 写死了 `requires: "cp"`（`items/relation_items.go:64`）。
- 关系卸道具时，卸的是**槽位**。`afterEnd` 对配置里的每个槽位调一次 `UnequipSlot`（`relation/relation.go:211-220`），它不知道哪款道具依赖哪种子类型。

### 4.6 装配：三个环怎么解开

`memory.NewStack`（`memory/stack.go:58-130`）是全程序唯一的装配点。

```mermaid
flowchart TB
    subgraph S1[第 1、2 步：先造空壳]
        RS[relation.Service<br/>还没有卸下器]
        LG[engine.LateGranter<br/>还没有引擎]
    end
    subgraph S2[第 3 步：道具册]
        CAT[items.Catalog，各道具领走自己的端口] --> REG[item.Registry]
    end
    subgraph S3[第 4 步：引擎]
        ENG[engine.New]
    end
    RS --> CAT
    LG --> CAT
    REG --> ENG
    ENG -- Bind --> LG
    ENG -- BindUnequipper --> RS
```

三处循环依赖都用同一个套路解开：先造空壳交给道具，引擎造好后再回注。DESIGN.md 把它们叫作三个环，其中第三个（引擎到关系）根本没形成，因为职责切对了。

## 5. 代码地图

| 步骤 | 文件:行号 | 作用 | 可信度 |
|---|---|---|---|
| 实例与注册表 | `item/instance.go:9-104` | `Instance` 的 11 个字段、`Registry`、三个能力查询辅助函数 | ✅ |
| 能力接口 | `item/item.go:14-91` | `Item` 加 10 个可选接口 | ✅ |
| 领域错误 | `item/errors.go:6-33` | 13 个哨兵错误，调用方用 `errors.Is` 判别 | ✅ |
| 存储端口 | `engine/engine.go:22-43` | `InstanceStore`（6 个方法，带 CAS）、`IdempotencyStore` | ✅ |
| 幂等与事件 | `engine/engine.go:122-155` | `claim` / `release` / `publish` | ✅ |
| 发放 | `engine/grant.go:43-136` | `Grant`、`tryMerge` | ✅ |
| 使用 | `engine/use.go:48-139` | `Use`，含预扣、执行、退款 | ✅ |
| 延迟发放器 | `engine/use.go:146-178` | `LateGranter`，解开宝箱到引擎的环 | ✅ |
| 穿戴 | `engine/equip.go:16-136` | `Equip`、`Unequip`、`UnequipSlot`、槽位计数 | ✅ |
| 到期 | `engine/expire.go:46-149` | `RunExpiry`、`handleExpired`、`downgrade` | ✅ |
| 展示快照 | `engine/profile.go:40-144` | 四个比较器、`DefaultSortPolicy`、`BuildProfile` | ✅ |
| 能力片段 | `items/fragments.go:18-120` | 7 个可嵌入的 struct | ✅ |
| 道具册 | `items/catalog.go:40-126` | `Deps` 和 22 个道具 ID 的登记 | ✅ |
| 能力对照表 | `items/capabilities.go:14-120` | 编译期断言 | ✅ |
| 消耗品 | `items/consumables.go:15-238` | 改名卡、飘屏卡、货币包、宝箱 | ✅ |
| 穿戴类道具 | `items/wearable_items.go:17-172` | 座驾、头饰、勋章、铭牌、气泡、头像框 | ✅ |
| 关系类道具 | `items/relation_items.go:22-75` | 关系卡、CP 戒指 | ✅ |
| 会员 | `items/vip.go:20-54` | VIP 和降级链 | ✅ |
| 关系服务 | `relation/relation.go:146-250` | `Bind`、`Dissolve`、`RunExpiry`、`afterEnd`、`HasActive` | ✅ |
| 内存 CAS 仓储 | `memory/repo.go:87-114` | `Update` / `Delete` 的条件写，读写都返回副本 | ✅ |
| 事件总线 | `memory/repo.go:155-200` | 记录全部事件，同步分发 | ✅ |
| 装配 | `memory/stack.go:58-130` | `NewStack` 的五步 | ✅ |

## 6. 架构评价

### 6.1 站得住的部分

**依赖方向可机器验证。** `go list -deps ./engine` 的结果里没有 `items` 包，所以「引擎不认识具体道具」不只是一句口号。新增一款道具确实只需要写 struct、登记 `Catalog`、补一行断言。

**原型不可变。** `Bind` 用值复制产出副本，私有依赖跟着副本走。`TestBindDoesNotMutatePrototype` 专门验证了这一点。多个玩家同时用同一款卡，各拿各的副本，不需要加锁。

**先扣减后执行。** 这个顺序堵住了一个真实的漏洞：两个请求各执行一遍效果，却只扣一次。设计文档把「为什么不能反过来」讲清楚了，并且有并发测试。

**可测试性。** 时钟（`memory.Clock.Advance`）、随机数（`port.Rand`）、全部外部端口都能注入。22 个测试没有一个靠 `sleep`。

**约束写在 AGENTS.md 里，并且和代码一致。** 我逐条核对过：引擎不具名道具、依赖方向、参数不走 map、校验在 `Bind` 里、`LateGranter` 和 `BindUnequipper` 存在。所读文件里导出的类型和函数都有中文 godoc 注释，唯一的形式差异是 `item/item.go:100-110` 的 9 个 `Slot` 常量用的是行尾注释。

### 6.2 风险与缺口

按严重程度排序。前五条是读代码推出来的，还没有写测试复现，所以标 🔶。

| 编号 | 问题 | 位置 | 说明 | 可信度 |
|---|---|---|---|---|
| R1 | 槽位容量校验有竞态 | `engine/equip.go:45-59` | 容量是「数一遍再写」两步，而 CAS 只锁被穿的那一个实例。两个**不同**实例并发穿进容量为 1 的槽位，各自版本号都对得上，双双成功。`-race` 检测不到，因为这不是数据竞争，是逻辑上的时间窗口。`TestEquipSlotCapacity` 只测了串行 | 🔶 |
| R2 | 退款会被无关并发打挂 | `engine/use.go:112-122`、`use.go:129-133` | 预扣之后，如果同一个实例被并发改动，版本号就被推走了，退款的 `Update` 冲突。能触发它的正常操作有两个：`Grant` 合并进一个 `Count` 暂时为 0 的格子（`grant.go:111-127` 没有排除它），或者对既可穿又可用的道具并发 `Equip`。结果是玩家的份额丢了，或者效果已经生效却返回错误 | 🔶 |
| R3 | 存储端口没有事务边界 | `engine/engine.go:22-35`、`engine/expire.go:134-139` | `InstanceStore` 只有单实例的 CAS 原语。降级是「先 `Create` 新的、再 `Delete` 旧的」，中间崩溃的话，旧实例下次扫描还会被捡起来再降一次，玩家多拿一份。另外两条过期策略是自愈的，只有降级不是。适配器补不了这个洞，因为接口形状里没有事务概念 | 🔶 |
| R4 | 关系解除的联动按槽位不按类型 | `relation/relation.go:93-94`、`229-234`；`memory/stack.go:80-84` | `NewStack` 没有配置 `SlotsOnDissolve`，所以任何类型的关系解除都会卸下 `relation` 和 `cp_ring` 两个槽位。比如挚友关系到期，会把仍然有效的 CP 戒指也卸掉。玩家有两个挚友关系、解除其中一个时，关系卡也会被卸 | 🔶 |
| R5 | `Dissolve` 没有乐观锁 | `relation/relation.go:173-186`、`66` | `Repo.Update` 不带版本号，和引擎的纪律不一致。并发解除同一段关系会发两条 `relation.dissolved` 事件 | 🔶 |
| R6 | 门槛依赖缺失时放行 | `items/fragments.go:81-83`、`103-105` | `levels` 或 `checker` 为 nil 时 `CanEquip` 直接返回 nil。装配漏接端口，等级门槛和关系门槛就静默失效。对「必须先有 CP 关系」这类约束，拒绝比放行更稳妥 | 🔶 |
| R7 | 部分成功时同时返回结果和错误 | `engine/use.go:138` | 调用方按惯例先判 `err != nil`，就看不到已经生效的 `Consumed` | 🔶 |
| R8 | 降级后新实例是未穿戴状态 | `engine/expire.go:71-76`、`125-133` | 会员从月卡降到周卡后，`vip_level` 从快照里消失，要手动再穿 | ❓ |
| R9 | `MaxStack` 只在合并时生效 | `engine/grant.go:83-95` | 新建实例不检查 `Count` 是否超过上限。发 500 张改名卡（上限 99）会得到一个 500 的格子 | 🔶 |
| R10 | 容量计数不排除已过期的穿戴实例 | `engine/equip.go:124` | 快照里排除了（`profile.go:95`），计数里没排除。扫描间隔内新穿戴会报 `ErrSlotFull` | 🔶 |
| R11 | 修饰符「后者覆盖」依赖未定义的顺序 | `engine/profile.go:115-119` | `ListByOwner` 接口不保证顺序。目前每个键只对应一个槽位所以碰不上，一旦两个道具给同一个键，谁赢取决于存储实现 | 🔶 |
| R12 | 文档漂移 | README、`docs/DESIGN.md` | 「八种能力 / 8 个接口 / 8 处断言」实际是 10 个接口、十多处断言。README 把头像框列为内置道具，但 `NewAvatar` 从未被 `Catalog` 调用，发 `avatar_*` 会报未知道具 | ✅ |
| R13 | 事件没有 outbox | `event/event.go:1-5` | 文档明示「发布失败不回滚」。状态已提交后进程崩溃，事件就丢了。订阅者是同步调用的，panic 会向上传到引擎调用方。属于已声明边界 | ✅ |
| R14 | 测试缺口 | — | 没有覆盖：退款路径、部分成功、并发穿戴、降级后的穿戴状态、`Dissolve` 幂等、自定义 `SlotsOnDissolve`、`LateGranter` 未绑定时报错 | ✅ |

### 6.3 这套设计的边界

这些不是 bug，是设计选择的代价。知道它们在哪里，加东西的时候才不会撞上。

**实例状态是固定的 11 个字段。** 道具是全服共享的原型，所以任何「每份实例各不相同」的数据只能放在 `item.Instance` 上。如果以后有道具需要自己的实例级状态（比如装备的随机词条、充电次数），就得改 `item/instance.go`，还要改每一个 `InstanceStore` 实现的持久化。DESIGN.md 第 7 节说「新增能力改动落在两个文件里」，这是在能力不需要实例状态的前提下才成立。

**类型断言散在五个文件里。** 10 个接口对应十多处断言。目前规模下完全可控，但它意味着「引擎对某项能力做了什么」没有一处能看全，要靠搜索 `item.` 前缀。

**动态类型只留在了出口。** 输入侧的规矩很严，参数必须是 struct 字段。但出口侧的 `Modifier.Value` 是 `any`，`Event.Extra` 是 `map[string]any`，`Snapshot.Modifiers` 是 `map[string]any`。消费事件和快照的下游拿不到编译期保护。

**上新道具必须发版。** 这是有意放弃的能力，DESIGN.md 第 1 节讲得很清楚。

## 7. 待确认问题

| 优先级 | 问题 | 为什么需要确认 | 建议问谁 |
|---|---|---|---|
| 高 | R1 到 R3 是否已知？是否打算在接真实存储之前处理？ | 这三条决定了「实现 `InstanceStore` 即可上线」这句话能不能成立 | 原作者 |
| 中 | 关系解除默认卸下两个槽位，是有意的粗粒度，还是漏配了 `SlotsOnDissolve`？ | 影响玩家体验：挚友关系到期会把 CP 戒指卸掉 | 产品 / 原作者 |
| 中 | VIP 降级后要不要自动重新穿戴？ | 影响「会员身份不中断」这个业务预期 | 产品 |
| 中 | 门槛片段在依赖缺失时放行，是有意的宽松还是疏忽？ | 关系到装配出错时的行为 | 原作者 |
| 低 | 三个版本两天内重写了两次（见更新记录），当前形态稳定了吗？ | 决定值不值得现在投入修 R1 到 R3 | 原作者 |

## 附：这个仓库怎么走到今天的

git 历史只有两天，23 个提交，但架构换了三次（🔶 下面是从提交信息和 `git grep` 推出来的，没有逐个读旧代码）：

| 版本 | 提交 | 形态 |
|---|---|---|
| v1 | `401396f` 到 `8f43a09`（09-21，21 个提交） | 分层的 DDD 结构（`domain` / `application` / `catalog` / `infrastructure`），道具是「模板 + `Behaviors` 配置 map」，行为通过 command 注入端口执行。`catalog/catalog.go` 里 `Behaviors` 出现了 22 次 |
| v2 | `0548cad`（09-22） | 压成一个 `item` 包，道具改成显式 Go 类型，带一个 820 行的 `catalog`。配置 map 已经没了 |
| v3 | `02cf24f`（09-22，当前） | 引擎居中，道具是 struct 加片段，`items/capabilities.go` 用编译期断言取代配置表 |

v1 的最后几个提交（「Narrow all item services to consumer-defined interfaces」「Inject each command with only its own ports」「Materialize use params into commands」）说明当时已经在解决「端口要窄」「参数要有类型」这两个问题，只是用的是 command 机制。v3 用 struct 字段加 `Bind` 把同一个问题解得更直接。`items/capabilities.go:7` 的注释「它取代了旧版模板里的 Behaviors 配置 map」说的就是这段历史。

## 更新记录

| 日期 | 内容 |
|---|---|
| 2026-11-29 | 首次生成：分层依赖、核心抽象、六条主链路、14 条风险与边界 |
