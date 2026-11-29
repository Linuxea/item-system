# AGENTS.md

Go library (`github.com/Linuxea/item-system`). No CI, no Makefile, no generated code, no
third-party deps: plain Go toolchain, stdlib only. It is a library, not a service: no server,
no scheduler; the only entrypoint is the demo `go run ./example`.
Read `docs/DESIGN.md` before changing anything structural.

## Verify before committing

```sh
gofmt -w . && go vet ./... && CGO_ENABLED=1 go test -race ./...
```

- `CGO_ENABLED=1` is required: `go env CGO_ENABLED` is 0 on this machine, so a bare
  `go test -race` fails with "requires cgo". Plain `go test ./...` runs but skips the race
  check that matters here (repos and the event bus are accessed concurrently).
- Single test: `CGO_ENABLED=1 go test -race -run 'TestName' ./memory`. Tests exist only in
  `./items` (unit, `package items`) and `./memory` (`package memory_test`); every other
  package reports `[no test files]`.

## Core rule

An item's capabilities are the interfaces it implements (`item/item.go`). No config maps,
no registry of behavior strings, no reflection. The engine branches only via type assertion.

## Hard rules (review blockers)

- **`engine/` must not name a concrete item.** Verify with
  `go list -deps ./engine | grep item-system/items` — it must print nothing.
  (Grepping for `items.` gives false positives: `e.items` is the registry field.)
- **Dependency direction**: `item` and `port` import nothing of ours. `items → item + port`.
  `engine → item + event`. `relation → item + event`. `memory` is the only package that
  imports everything; it is the composition root.
- **Chinese comments required**: every exported identifier gets a godoc comment starting
  with the identifier name, and error strings are Chinese too (`item/errors.go`). Key
  invariants (the deduct-before-execute ordering, CAS, the Bind copy, the three wiring
  cycles) get inline comments. No commented-out code.
- **Parameters are struct fields, never a map crossing an interface.** `Use(ctx, owner)`
  takes no params. User input binds in the item's own `Bind`, which copies the prototype.
  Never mutate a prototype.
- **Validation happens in `Bind`, before any side effect.** A failed `Bind` must leave the
  player's inventory untouched.
- **Use deducts before executing.** Do not "simplify" this to execute-then-deduct; it
  reopens a concurrency hole. See `TestConcurrentUseDeductsExactlyOnce`.
- **New item = new struct in `items/` + a line in `Catalog` + its row in
  `items/capabilities.go`.** Never a change to `engine/`.
- **New capability = an interface in `item/item.go` + the type assertion(s) in `engine/`
  that ask for it + a rejection test.** Today that is one or two sites (`Expirable` and
  `Bindable` are asked in both `grant.go` and `expire.go`). Existing items stay untouched.
- `engine.LateGranter` and `relation.Service.BindUnequipper` exist to break wiring cycles.
  Do not remove them.

## Testing conventions

- Tests that need the wired stack live in `package memory_test` (external test package).
- Shared helpers `epoch`, `newStack(t)`, `grant(t, s, owner, itemID, n)` are defined in
  `memory/grant_use_test.go` and used by all `memory_test` files: reuse them, never redefine.
  `newStack` sets level 50 for `u1` and `u2` only; any other owner is level 0 and fails
  the mount level gates.
- Deterministic time: `memory.NewStack(memory.StackOptions{Now: epoch})`, then
  `s.Clock.Advance(d)`. Never sleep.
- Expiry is pull-based, nothing expires on its own: after `Advance`, call
  `s.Engine.RunExpiry(ctx)` for items and `s.Relations.RunExpiry(ctx)` for relations.
- RNG: `NewStack` already defaults to `func(int64) int64 { return 0 }` (always the first
  chest prize). Pass `StackOptions.Rand` only to test other rolls.
- Every new capability needs a test proving items *without* it are rejected
  (see `TestUseNotUsableItem`, `TestEquipNotEquippable`).

## Wiring

- `memory.NewStack` (`memory/stack.go`) is the reference composition order: build
  `relation.Service` and `engine.NewLateGranter` as shells, then `items.Catalog(items.Deps{…})`,
  then `engine.New`, then `granter.Bind(eng)` and `relSvc.BindUnequipper(eng)`. A hand-written
  composition root (e.g. a real database adapter) must keep that order.
- `levelGate` and `relationGate` pass silently when their port is nil (`items/fragments.go`).
  Leaving `Deps.Levels` or `Deps.Relations` unwired disables the gate instead of failing loudly.

## Gotchas

- `Bind` means three things: `item.Parameterized.Bind` copies the prototype and binds player
  input; `relation.Service.Bind` creates a relation; `LateGranter.Bind` and
  `BindUnequipper` inject the engine after construction.
- Chest prize IDs (`items.ChestEntry.ItemID`) and VIP `downgradeTo` are plain strings resolved
  at run time: a typo only fails when the chest is opened or the item expires.
- CAS is per instance. `Equip` checks slot capacity by listing the owner's instances and then
  writing one instance, so a concurrent equip of a different instance into the same slot is
  not caught. The refund in `Use` is a version-guarded `Update` on the same instance, so any
  concurrent write to it (e.g. a `Grant` merging into that stack) makes the refund fail.
  Walkthrough and open-risk list (read from code, not yet reproduced by tests):
  `docs/onboarding/architecture.md`.

## Git

- Commit message: one imperative English sentence, no trailing period.
- One logical unit per commit.
