# Entities, reducers and stores

An **entity** is saved data the console can read by key, edit, revert and
investigate: a player profile, an inventory, a world document, a matchmaking
pool. Its shape is declared once as a GreenTea type, and it changes only
through **reducers**. Data entities sit on Ledger (`xoifaii/ledger@7.3.1`) in a
DataStore; MemoryStore entities sit on a sorted map or a queue.

Don't write a raw DataStore wrapper for data an operator may ever need to look
at or fix. The console can only reach a store opened through `Control.Store`.

Entities are declared in `Definitions` modules, never with `:Declare` in the
file that uses them.

## Declaring a data entity

```luau
local Control = require("@game/ReplicatedStorage/CraftsmanPackages/CraftsmanControl")
local gt = Control.GreenTea

local Amount = gt.number({ integer = true, range = "[1, 100000]" })

local State = gt.build(gt.table({
	Coins = gt.meta(gt.number({ integer = true, range = "[0, 1000000]" }), { Currency = true }),
	Level = gt.number({ integer = true, range = "[1, 100]" }),
	Visits = gt.number({ integer = true, range = "[0, 1000000]" }),
}))

local Profile = Control.Scope("Profile"):Entity({
	Label = "Player profile",
	Store = { Name = "PlayerData" },
	KeyedBy = "Player",
	State = State,
	Default = { Coins = 100, Level = 1, Visits = 0 },
	Shared = { Level = true },
})

local Reducers = {}

Reducers.AddCoins = Profile.Writes({ Amount = Amount }).Grants("Amount").Then(function(state, fields)
	return { Coins = state.Coins + fields.Amount }
end)

Reducers.LevelUp = Profile.Writes({}).NoImpact().Then(function(state)
	return { Level = state.Level + 1 }
end)

Reducers.RecordVisit = Profile.Writes({}).Then(function(state)
	return { Visits = state.Visits + 1 }
end)

return Profile:Reducers(Reducers)
```

| Entity option | Meaning |
|---|---|
| `Store = { Name = "..." }` | The DataStore. The name is also what the console lists, so a mismatch with what the game really writes reads as an empty store, silently |
| `KeyedBy` | `"Player"` (keyed by UserId, with sessions) or `"String"` (any key, written by key) |
| `State` | `gt.build(gt.table({...}))`: the whole shape. The console's editor, params and revert are derived from it |
| `Default` | The document a new key starts from. Required on a ledger entity. Every field of `State`, optional ones included, must be in `Default` or a migration's `Fields`, or the declaration errors. A memorystore entity without one is read-only: no reducers, and `Control.Store` refuses it |
| `Shared` | Fields other players may receive through replication |
| `Owner` | Fields the owner receives; without it they receive every field not starting `_` |
| `Migrations` | Save-data migrations. They belong here, never on `Control.Store` |
| `Label` | Name in the console |
| `Sections` | Optional, ledger only. Groups `State`'s **top-level** fields into parts the console shows as their own rows and cards, still one document in one key: `{ { Label = "Currency", Fields = { "Gold", "Gems" } }, "Inventory", "Stats" }`, where a string is one field named by itself. A field may be in one section at most; fields in none show as Other |

Two entities may never name the same `Store` (compared ignoring case): the
declaration refuses it. To keep several parts of a player's data in one key,
which saves DataStore budget (every key costs an active player about 2 reads
and 2 writes a minute), nest them in one entity's `State` and declare
`Sections`. Group fields that are written together, and keep a large part that
rarely changes in an entity of its own, because the whole document is rewritten
whenever any part changes.

## Reducers

`Entity.Writes(fieldTypes).Then(function(state, fields) ... end)`:

- `Then` returns **a table of the fields that changed**, or **`nil` to refuse**.
- **Never read a clock, `math.random` or anything outside `state` and
  `fields`.** Ledger runs a reducer again whenever it judges an op on a newer
  saved state, and Studio runs it repeatedly and warns if the runs differ. Pass
  an instant in as a field.
- **Never change `state` or anything inside it.** Build new tables for what
  changes. Since Ledger 7.2 a live server refuses a reducer that writes into
  the state it was given, as Studio always did.
- A bare `.Writes(...).Then(fn)` is **private to the game**. Chaining an impact
  (`.Grants(field)`, `.Transfers(field)`, `.Prices(field?)`, `.NoImpact()`) or
  any refinement makes it an **operation** in the console's catalogue, and then
  the impact is required.
- Refinements: `.Label(text)`, `.Named(key)`, `.Permission(key)`,
  `.Tier("routine" | "valued" | "structural")`, `.Section(label)`,
  `.Irreversible()`, `.Factor(f)`, `.Approver(bool)`, `.Constrain(c)`.
- `.Section("Currency")` names one of the entity's `Sections` labels (matched
  ignoring case), so the console shows the action when a moderator picks that
  section. An action without it shows under every section. It is refused when
  the entity declares no `Sections` or no section of that label, and when it is
  called twice.
- `.Grants("Amount")` names the field that hands out value, which budgets meter.
- Don't write a generic "SetField" reducer for admins: the console already gets
  a provided edit operation for every field of `State`.
- Names beginning `_` are reserved.

## Opening the store

In the **`Stores` ModuleScript** (`ServerScriptService.Craftsman.Control.Stores`),
which returns `Control`. Never in a Script: the console's sessions require this
module and run no Scripts.

```luau
local Control = require("@game/ReplicatedStorage/CraftsmanPackages/CraftsmanControl")
local Ledger = require("@game/ReplicatedStorage/CraftsmanPackages/Ledger")
local Player = require("./Player")

local profiles = Control.Store({
	Entity = Player.Profile,
	Ledger = Ledger,
	-- OnApplied = function(key, kind, fields, state, opId) end, -- at once, before a session's save
	-- OnSaved = function(key, kind, fields, state, opId) end, -- once, when the change is known to be saved
	-- OnTurned = function(key, kind, fields, why, opId) end, -- once, when it was not saved or cannot be known
	-- OnLoadFailed = function(player, reason) end, -- having one stops the kick; the player stays with no session
	-- SaveInterval = 60, -- seconds between saves of queued changes; default 30. Longer saves budget, but a crash loses more
})

return Control
```

The module that opens a store can also export the handle for game code, or the
game reaches it through the entity's reducers, below.

## Writing

A player-keyed store holds a **session** per player:

```luau
Players.PlayerAdded:Connect(function(player)
	profiles.Load(player) -- yields
	if profiles.Session(player) == nil then
		return -- the load failed
	end
	Player.Profile.RecordVisit(player, {})
end)

Players.PlayerRemoving:Connect(function(player)
	profiles.Unload(player)
end)
```

- `Entity.Reducer(target, fields) -> (ok, reason?, detail?)` calls a reducer by
  name. On a player-keyed entity the target is the Player and it applies to
  their session; on a string-keyed or MemoryStore entity it is the key and it
  writes through.
- The same through the handle: `store.Apply(player, "AddCoins", fields)` (a
  session) and `store.Edit(key, "AddCoins", fields)` (by key, durable once it
  returns true). `store.Read(key)` reads a document.
- `reason` is Ledger's word (`Refused`, `Unresolved`, `Busy`...). `Unresolved`
  means it may have landed: never retry a grant on it blindly.
- **A console edit lands in the DataStore**, and a server holding that player's
  session sees it at its next save or idle read, up to 120 seconds. Call
  `profiles.Session(player):Refresh()`, which yields and returns `(ok, reason)`,
  when told an edit landed. `OnApplied`
  fires in the process that wrote, and a console edit runs in a Luau Execution
  session rather than the live server, so use it to publish a MessagingService
  nudge that the live server listens for.

## Knowing a write was saved

From Control 0.11.14. `Apply` answers before anything is saved: Ledger saves a
session's changes together, every 30 seconds or at a flush, a `Commit` or an
unload, and judges each one again then. So a `true` from `Apply` is not a save.

| Call | Answers | Saved when it answers `true`? |
|---|---|---|
| `store.Apply(player, kind, fields)` | `ok, reason?, detail?, applied?` | No. `applied` is Ledger's handle for the queued change |
| `store.Commit(player, kind, fields, options?)` | `ok, reason?, detail?, state?, outcome?` | Yes. It also saves the changes queued before it, in the same write |
| `store.Edit(key, kind, fields)` | `ok, reason?, detail?, state?, outcome?` | Yes |
| `store.Confirm(key, id, kind, fields, idAt)` | `ok, reason?, detail?, state?, outcome?` | Yes |

- **`Commit` is what a "Saving…" label waits on.** On `true`, `state` is the
  saved document. On `Refused`, `state` is what refused it. `options` is
  `{ Id, IdAt }`, both or neither, with `IdAt` from `store.Now()` at the first
  send: resending the same pair applies once.
- **`Unresolved` means the save did not answer in time, and Ledger keeps
  sending it.** The fifth value is then an `outcome`: `outcome:Wait(timeout?)`
  yields and gives `true` once it saved, or `false` and a reason, or nothing if
  the timeout came first. `outcome:Happened()` says whether it is known. Keep
  the label up until it settles, and never resend an unnamed grant on
  `Unresolved`.
- **`OnSaved` fires once per change, when it is known to be saved**: a queued
  `Apply` when its save lands, and a `Commit`, `Edit` or `Confirm` when it
  answers `true` or its `outcome` later settles `true`. Count analytics there,
  never in `OnApplied`. For a queued `Apply` and a late landing, `state` is nil.
- **`OnTurned` fires once when a change was not saved**: Ledger turned it away
  at the save (`why` is its word, such as `Cut`), an `outcome` settled false, or
  it cannot be known (`why` is `"Unknown"`).
- **`store.WatchFates(listener)`** hears every queued `Apply`'s end, on any
  session of that store, and returns a function that stops it. The listener
  gets `{ Key, Kind, Fields, Fate, Why, Applied }`, with `Fate` one of `"Took"`,
  `"Turned"` or `"Unknown"` and `Key` the Player. Match a change by
  `Applied.CallId` against the handle `Apply` returned, never by table identity.
- **A change still queued when a session is unloaded during an outage is
  chased.** Ledger stops reporting once the session ends, so Control asks
  about each one, at 10 seconds and then less often for about five minutes,
  and reports it as saved, turned or unknown. It costs one request per queued
  change per ask, and only when something listens.
- A named change reports `OnSaved` once per server, however often it is resent.
  A `Commit` has no fate, so nothing reports twice.
- `OnApplied` is unchanged: it fires at once, and not for a late landing.
- A reducer accessor (`Player.Profile.RecordVisit(player, {})`) is `Apply`, and
  hands back the same values. To save before answering, call `store.Commit`
  with the reducer's name.

## Replicating to clients

Data entities only. On the server, after the store opens:

```luau
Control.Replicate(profiles, {
	Level = function(subject: Player, viewer: Player)
		return subject.Team == viewer.Team
	end,
})
```

The share table names exactly the entity's `Shared` keys. A player-keyed store
also streams each player's own document to them (`Owner` narrows it; pass
`{ Owner = false }` as a third argument to stop it). A string-keyed store
streams a key only after `Share(key)`.

On the client, require the same declaration:

```luau
local replica = Control.Replica(Player.Profile)

replica.Observe().Subscribe(function(state)
	label.Text = `Coins: {state.Coins}`
end)

replica.Select(function(state) return state.Coins end).Subscribe(PlayCoinSound)

replica.Of(other.UserId).Observe().Subscribe(function(shared)
	nameplate.Text = `Lv {shared.Level}`
end)
```

Don't build a separate RemoteEvent for this data.

## MemoryStore entities

```luau
local Pool = Control.Scope("Pool"):Entity({
	Label = "Matchmaking pool",
	Memory = { Structure = "SortedMap", Name = "MatchmakingPool" }, -- or "Queue"
	State = State,
	Default = { Region = "none", Skill = 0, QueuedAt = 0 },
})

local Enter = Pool.Writes({ Region = Region, Skill = Skill, QueuedAt = QueuedAt }).Then(function(_, fields)
	return { Region = fields.Region, Skill = fields.Skill, QueuedAt = fields.QueuedAt }
end)

return Pool:Reducers({ Enter = Enter })
```

```luau
-- in Stores; no Ledger
Control.Store({
	Entity = Pool,
	Expiry = 600,
	SortKey = function(state) return state.Skill end, -- sorted map only
})
```

- No hash maps (Open Cloud cannot read them). No history, so no revert.
- A sorted-map key is at most 128 bytes. A queue reducer takes no key, and
  must be `.Irreversible()` when it is exposed as an operation.
- Reading a queue from the console hides its items from the game for a while,
  so the console treats it as an operation, never a browse.
- MemoryStore entities do not replicate.
