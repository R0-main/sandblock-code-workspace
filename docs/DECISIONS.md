# Architecture decisions

This log records accepted cross-repository decisions. Change a decision only
with an explicit replacement entry; do not quietly contradict it in a child
repository.

## SB-001 — One meta-repository, four independent product repositories

**Status:** Accepted

The workspace root tracks documentation, agent context, bootstrap configuration,
and coordination scripts. `sandblock-code`, `sandblock-studio-plugin`,
`sandblock-rojo`, and `sandblock-ui` retain independent Git histories and
release lifecycles. The parent ignores child directories and does not turn them
into accidental submodules. `sandblock-ui` owns reusable web tokens and React
primitives; platform-specific product behavior remains in its owning product
repository.

## SB-002 — Sandblock Code v0 is a developer cockpit

**Status:** Accepted

v0 centers on one selected local project workspace, project settings, Project Skill utilities,
generation tools, runtime status, and one-click launch of the agent, MCP, Rojo,
and main Studio place. Task boards, backlog, planning, and team management are
outside v0 even if historical code for them still exists.

## SB-003 — The app owns project binding

**Status:** Accepted

Sandblock Code stores the repository path and project metadata, creates the
runtime identity, launches the agent in the repository, and gives it a
project-bound MCP endpoint. The LLM does not select a project by sending an
untrusted path during MCP connection. MCP Roots are not the architectural
foundation of project binding. The same boundary applies inside Studio: the
gateway resolves the official StudioMCP session from the connected plugin and
injects its opaque `studio_id`; an agent-facing tool cannot select an arbitrary
open Studio by supplying that id.

## SB-004 — v0 launches the main Roblox place only

**Status:** Replaced by [SB-027](#sb-027--agents-open-studio-and-work-in-disposable-place-copies)

Multi-place games may still exist, but v0 configures and opens one main place.
Additional place orchestration is added only when a real workflow requires it.

## SB-005 — Agents see one federated MCP gateway

**Status:** Accepted

Official StudioMCP tools and Sandblock-specific local/Studio tools are merged
behind one agent-facing endpoint. The gateway owns discovery, validation,
timeouts, errors, and correlation.

## SB-006 — Studio initiates an outbound bridge

**Status:** Accepted

The Luau plugin polls or streams outbound to the local gateway and returns
results. Sandblock Code issues approved runtime descriptors; the plugin never
scans arbitrary repositories. Automatic binding uses a short-lived launch
ticket and `PlaceId` validation, with an approved-runtime selector as fallback.

## SB-007 — The final Studio surface is one Sandblock plugin

**Status:** Accepted

The existing MCP bridge and Rojo user experience converge in the
Sandblock-branded dock plugin. The plugin owns connection feedback and project
selection. It may consume fork modules or protocols, but Sandblock product UI
does not require a broad permanent rewrite of Rojo core.

## SB-008 — Rojo is pinned and the fork remains narrow

**Status:** Accepted

The baseline is `v7.7.0-rc.1`. App, CLI/server, and plugin adapter compatibility
is pinned. Upstream updates are reviewed only when they offer concrete value or
compatibility/security fixes. License files and notices are preserved.

## SB-009 — Roblox game code uses native strict Luau

**Status:** Accepted

Sandblock game repositories do not add roblox-ts. The proven reference stack is
native strict Luau with Rojo, Wally, Knit/Component, Charm/CharmSync, a central
typed network layer, server authority, Lapis persistence, Trove cleanup, and a
repeatable local check script. A specific game can omit a package it does not
need, but should not introduce a second competing architecture casually.

## SB-010 — Project Skills are generated context routers

**Status:** Accepted

A Project Skill is generated from the approved GDD and the coding conventions
skill. It routes agents to focused, one-fact-one-source references instead of
copying the entire project into one prompt. Stable scope or architecture changes
update both the task plan and the Project Skill before the related Git push.

## SB-011 — Reuse search is conditional

**Status:** Accepted

Agents search the Sandblock systems/assets library when a task is non-trivial,
reuse-sensitive, or explicitly calls for an asset/system. Trivial local changes
do not pay a mandatory library-search tax. Generated assets stay project-local
until a human approves global promotion.

The library is scoped to every content type a game needs—reusable Luau systems,
models and map kits, UI and icons, VFX, sounds and music, and animations—so a
conditional search covers a whole mechanic instead of its code only.
[`ROBLOX_DEVELOPMENT_WORKFLOW.md`](ROBLOX_DEVELOPMENT_WORKFLOW.md) is canonical
for that list and for the search and promotion procedure.

## SB-012 — Visual verification is proportional and required when relevant

**Status:** Accepted

Map placement, UI, model, icon, thumbnail, and rendered changes use Studio
captures as part of verification. Purely textual or trivial code changes do not
require unnecessary screenshots.

## SB-013 — Human approvals remain explicit

**Status:** Accepted

Humans own final GDD decisions, planning, task completion state, global asset
promotion, publication, and post-launch Roblox Ads Manager decisions. Agents
can prepare and execute authorized development work but do not silently assume
these approvals.

## SB-014 — No Git worktrees in the Roblox/Rojo workflow

**Status:** Replaced by [SB-029](#sb-029--each-agent-codes-in-a-worktree-and-tests-in-a-copy-it-serves)

Feature or task branches are used as appropriate, but the workflow does not
depend on Git worktrees because they complicate Rojo and Roblox Studio binding.

## SB-015 — Game standards are GDD-gated

**Status:** Accepted

Mobile performance, console/gamepad support, localization, onboarding, daily
rewards, shop UX, shop calls to action, and like/join-group rewards are common
commercial Roblox considerations. They become implementation tasks only when
the approved GDD includes them.

## SB-016 — Sandblock Code serves projects to the plugin over a loopback runtime service

**Status:** Accepted

The Studio plugin discovers projects, and starts one project's Rojo server,
through a loopback HTTP service owned by the Electron main process (default
port `3071`). The plugin sends an opaque `runtimeId` and receives a runtime
descriptor whose Rojo URL is the service's own route for that project; repository
paths never cross that boundary, and every route except `/health` and that Rojo
route requires the `X-Sandblock-Runtime` header (see
[SB-020](#sb-020--rojo-is-part-of-sandblock-code)).

Rojo is started from the pinned fork build with the project repository as
working directory, not from the game repository's own toolchain, because a game
repository may pin a different Rojo or none at all while the vendored adapter
only speaks the pinned protocol. The plugin refuses to connect when the open
Studio place is not one of the project's declared `places` (see
[SB-018](#sb-018--a-project-declares-the-places-its-agents-may-reach)), before
any server starts.

Sync history flows the other way: the plugin reports connects, patches, and
disconnects to the same service, because Studio is the only side that sees a
patch land. Both that history and the gateway's tool history stay in memory and
describe the current session only.

## SB-017 — Creator Hub analytics is a separate process behind the same gateway

**Status:** Accepted

Roblox's Open Cloud Analytics Query API (announced 2026-08-24, API key scope
`universe.analytics:read`) is not offered to every account: the Sandblock
account's API key screen does not list the `universe-analytics` system, and
player feedback, benchmarks, insights, and alerts have no Open Cloud API at all.
So analytics are read the way the Creator Hub dashboard reads them: an
authenticated `.ROBLOSECURITY` session against endpoints Roblox does not
document. The metrics among them run on the same query engine the Open Cloud API
documents, so its metric reference describes them.

Those endpoints are pinned from the dashboard's own traffic, recorded by
`sandblock-code/scripts/capture-creator-hub.mjs` while someone browses the
Creator Hub, never guessed. They are treated as best effort: a tool reports that
a capability is unavailable rather than inventing a number, and the analytics
surface degrades one connector at a time.

Sandblock Code owns the credential. It is captured through the genuine Roblox
login page in an isolated, non-persistent Electron session, or pasted as a
fallback, verified against Roblox before storage, and kept in the OS keychain.
The renderer and every agent receive account metadata only. A dedicated analyst
account with the narrowest workable group role is preferred over an account that
owns Robux or administers a group.

The analytics server runs as its own process so its tools are not loaded while an
agent is writing game code. It is federated into the existing gateway as an
additional upstream, enabled per project in that project's settings. It does not become a second
agent-facing endpoint, which preserves [SB-005](#sb-005--agents-see-one-federated-mcp-gateway).

Its tools are read-only. Publication, moderation, Robux movement, ad campaigns,
and account mutation stay outside the tool surface, and interpretation of the
data remains a human decision under
[SB-013](#sb-013--human-approvals-remain-explicit).

**Amended by [SB-041](#sb-041--agents-run-the-creator-hubs-actions-on-their-own-game):**
the analytics server stays read-only, but agents now change their own game
through the Creator Hub actions, beside it.

Projects gain a resolved Roblox `universeId` alongside `mainPlaceId` in
`.sandblock-code.json`, because analytics are addressed by universe rather than
by place.

## SB-018 — A project declares the places its agents may reach

**Status:** Accepted

A game is several Roblox places, and an agent legitimately needs more than one:
a lobby and an arena are one project. But an agent that could reach any open
Studio would eventually edit a place belonging to another game, or a colleague's
scratch place that happens to be open.

So a project declares its places in `.sandblock-code.json`, and that list is an
allowlist. Sandblock Code is the only writer: the desktop declares places by
picking from the Studios open on the machine — at game creation, and in project
settings — so a place cannot be declared by typing a number nobody has opened.
Neither the plugin nor an agent can add one.

A game the desktop creates on Roblox itself is the one exception to "open in
Studio": its start place becomes the main place directly. The point stands,
since nobody typed that id either; Roblox handed it back to the app. The owner
is picked by the developer, from the connected accounts and their groups, and
the creation runs on that account's session, because Open Cloud cannot create a
universe. Only a project with no published place declared is offered it.

A second exception came with [SB-036](#sb-036--a-new-game-comes-with-its-agent-team-and-its-discord-channel):
`sandblock-code new --universe <id> --place <id>` declares an existing game by
typed ids, which the app accepts only after checking, read-only, that the
place belongs to that universe and that a connected account or one of its
groups owns it.

The Studio plugin refuses to connect from an undeclared place, and names the
declared ones instead of failing vaguely. It claims exactly one place on the
bridge, so Studios on different places of the same project connect side by side,
each with its own command queue. Two Studios on the same place are refused.
Studios from several projects share the bridge; [SB-019](#sb-019--agents-are-tied-to-one-project-so-several-games-run-at-once)
keeps each agent inside its own project.

Every agent call is addressed to one place. A session starts on the main place,
switches with `select_studio_place`, or overrides one call with a `place`
argument. The selection is per MCP client, so two agents can hold two places at
once instead of moving each other's target — which is the conflict this decision
exists to prevent, expressed one level up from the old single-Studio lock.

`mainPlaceId` stays in the config, in sync with the main place, and a project
written before this decision reads back as a single main place.

## SB-019 — Agents are tied to one project, so several games run at once

**Status:** Accepted — revises the "one project per bridge" rule SB-018 first
shipped with

The goal is to work on several games at the same time: a Studio, a Rojo server
and an agent per game, side by side. Locking the bridge to one project made that
impossible, and it protected the wrong thing — the danger was never two games
being connected, it was an agent reaching a game that is not its own.

So the lock moves from the bridge to the agent. Each project has its own MCP
endpoint, `/projects/<projectId>/mcp`, and a session opened there resolves places
inside that project only: another game's places cannot be listed, selected, or
reached by PlaceId, and a session id cannot be replayed on another project's
path. This implements the project-bound endpoint [SB-003](#sb-003--the-app-owns-project-binding)
already required.

What stays exclusive across projects is a place: one Studio holds a PlaceId,
whichever project claims it. A key such as `main` only names a place inside one
project, so two projects may both have one.

The unscoped `/mcp` endpoint keeps working while a single project is connected.
Once a second connects it refuses every Studio call and names the project
endpoints, because it has no way to tell which game its caller means.

Agents are bound without the LLM choosing anything. The agent Sandblock Code
launches gets its project endpoint through `--mcp-config`, under
`--strict-mcp-config`, so the developer's own user-scope servers stay out. An
agent opened by hand — Claude Code in a terminal or in the desktop Code tab, an
IDE extension, Cursor — reads `.mcp.json` or `.cursor/mcp.json`, which the app
writes into the game repository on an explicit action. Those files are keyed by
`projectId`, so linking first ensures `.sandblock-code.json` exists: an id
derived from this machine's path would break for anyone else who clones the
game.

Every Studio read and tool call names the project it belongs to, and working on
one game leaves the other projects' Studios, Rojo servers and agents running.
The in-window project switcher this decision first shipped with is replaced by a
window per project in [SB-022](#sb-022--a-project-window-is-the-projects-runtime).

## SB-020 — Rojo is part of Sandblock Code

**Status:** Accepted — supersedes SB-016's manual Rojo URL and its reuse of a
Rojo server the app did not start

Studio used to connect to Rojo on whatever port the project had been given, and
could also be pointed at a Rojo someone started by hand — through a manual URL
in the plugin, or because the app adopted a server already on the default port.
Both let a Rojo off the pinned protocol reach Studio: a game repository can pin
another Rojo, and a hand-run `rojo serve` uses it. With several games open at
once, a port per game also meant a port per game to keep free and reachable.

Rojo is now something Sandblock Code provides, not something it finds. The app
starts every server a project syncs through, from the pinned build, on an
internal port kept clear of Rojo's own default. Studio never sees that port: the
runtime service serves each project's Rojo at `/runtimes/<runtimeId>/rojo`,
forwarding Rojo's HTTP API and tunnelling its WebSocket, and the runtime
descriptor hands the plugin that route. The vendored adapter builds every Rojo
URL by appending `/api/...` to its base, so the fork needed no change.

A server the app did not start is never adopted, and the plugin has no Rojo URL
setting: without Sandblock Code there is nothing to sync with.

Rojo's own client cannot add the `X-Sandblock-Runtime` header, so the Rojo route
is exempt from it and refuses browsers instead — any request carrying `Origin`
or `Sec-Fetch-Site`, which Roblox Studio's HTTP and WebSocket clients never send.
That is stricter than Rojo itself, which accepts a WebSocket from any origin.

## SB-021 — Shared agent skills live in `sandblock-skills`

**Status:** Accepted

Amends SB-001: the workspace now coordinates five independent product
repositories. `sandblock-skills` (`git@ssh.git.shulkr.net:roblox/skills.git`)
owns the agent skills that are shared across games and are therefore owned by
neither one game repository nor the desktop application.

A skill belongs there when it encodes a reusable Sandblock workflow and its
inputs are configuration. A skill belongs in a game's own Project Skill when it
describes that game specifically. The Roblox thumbnail workflow is the first
case: the discovery, ranking, and generation engine is shared, while the
per-game subjects, palettes, and place bindings stay with the game.

Nothing in the extracted system may depend on the historical monorepository at
runtime. Migrating a skill out of it is what retires that dependency; pointing
the desktop application at a skill still living there is not an acceptable
substitute.

**Current:** the repository is registered in `workspace.json`, ignored by the
meta-repository, and cloned by `npm run bootstrap`. It carries seventeen
skills, listed in its README: the thumbnail workflow, the orchestrator's guide,
the team's review conventions, and the creation skills gathered on 2026-10-07
from `build-tests` and the games (VFX, stud-style models, maps and asset kits,
animations, sounds, localization, controller glyphs), each with the tools it
runs. Games receive them as committed copies: the boilerplate's
`scripts/sync-skills.sh` copies `skills/` into the game's `.claude/skills/` and
records the commit and a fingerprint per skill in `.claude/sandblock-skills.json`,
so a skill changed inside a game is reported instead of overwritten. A skill is
improved in this repository, then synced; never edited in a game.

**Target:** Sandblock Code resolves shared skills from this repository when it
launches a coding agent, or runs the sync for the games it creates.

## SB-022 — A project window is the project's runtime

**Status:** Accepted — revises the single switching window described in
[SB-019](#sb-019--agents-are-tied-to-one-project-so-several-games-run-at-once)

SB-019 made it possible to work on several games at once, but the desktop still
showed them through one window with a project switcher. That leaves the developer
reading one game while the process runs three, and every surface in the window —
Studio status, Rojo state, tool history — has to be re-read on each switch to
avoid describing the wrong game.

Sandblock Code therefore runs one main process and opens one window per project.
The app starts on a launcher: the list of registered games. Opening one opens its
window, fixed on that project for as long as it exists. There is no in-window
switcher, so a window can never display one game while the call it sends goes to
another, and two games sit side by side on screen instead of taking turns.

What is shared stays in the main process behind those windows: the MCP gateway
and its per-project endpoints, the loopback runtime service, the project
registry, the Roblox account, and the agent sessions. A window is a view and a
set of controls, never a second copy of a service.

What belongs to one project belongs to its window. A project's Rojo server starts
when its window opens and stops when that window closes: nothing keeps syncing a
game nobody has open. The plugin can still ask the runtime service to serve a
project — that request opens the project's window first, so *Rojo is running* and
*its window is open* stay the same statement from either side. The runtime
service lists the projects with a window open first, most recently focused first,
replacing the single "selected repository" the old window declared.

Closing the last window quits the app. The main process is where the gateway, the
runtime service and every Rojo server live; left running with nothing on screen
it would keep serving games nobody has open.

## SB-023 — A place syncs its own Rojo project

**Status:** Accepted — refines
[SB-020](#sb-020--rojo-is-part-of-sandblock-code)

An experience can be several places that share code but not their tree: a lobby
and a game that both mount `code/core`, each beside its own `code/lobby` or
`code/game`. The project config named one Rojo file and Sandblock Code ran one
server per repository, so whichever file that was reached every Studio of the
project. The game place of `stop-the-eruption` was synced with the lobby's
project, without an error or a warning, and ran the other place's code.

A declared place may therefore name its own Rojo project with
`places[].rojoProject`; a place without one syncs the project's `rojoProject`,
so single-place projects do not change. Sandblock Code runs one `rojo serve` per
distinct project file, each on its own internal port, and places naming the same
file share its session.

The Studio's `PlaceId` is the routing key. The plugin sends it when it asks for
a runtime; the runtime service resolves it to the declared place, the place to
its project file, and the file to its session, and hands back that place's route
`/runtimes/<runtimeId>/places/<key>/rojo`. A `PlaceId` the project does not
declare gets no session, and an unpublished place is served only when every
place syncs the same file. Nothing falls back to the main place's tree: a silent
fallback is exactly how the wrong code reached a place.

Routing is also checked after the fact. The plugin reports the DataModel name it
synced; when it is not the `name` of the Rojo project the place declares, the
place shows the error with the expected and received files in the project's
window, and the plugin stops the sync. The runtime API moves to version 3. An
older plugin names no place: it keeps working while every place syncs one file,
and is refused, with a message to update, once they differ.

## SB-024 — A thumbnail variant sees the game read-only, and can be continued

**Status:** Accepted

A variant run edited a thumbnail knowing only the base image and the
repository, so the art showed generic characters and effects rather than the
game's own. And it ended with its image: asking for one more change meant a new
run from scratch, without what the last one had learned.

A variant run is therefore given the project's **capture** endpoint,
`/projects/<projectId>/capture/mcp`. It serves the same project as
`/projects/<projectId>/mcp`, but only tools that cannot change the place: finding
and inspecting instances, photographing models and UI, and
`render_2d_asset_id`, which shows image assets such as particle textures by id.
The filter is at the gateway, so an unlisted tool is not callable by name
either, and a session opened on one profile cannot be replayed on the other.
There is no unscoped capture endpoint. Access is chosen per run with a switch
in the variant dialog: on by default when a Studio has one of the project's
places open, off otherwise, and off means the run has no MCP server at all.

Codex runs with `--ignore-user-config`, because the person's own `config.toml`
may declare the full gateway and a `-c` override can add a server but never
remove one. The capture server is the run's only MCP server, and its tools are
approved without asking — safe only because the gateway serves it read-only.

A run keeps its Codex session and its scratch directory after a turn ends. A
follow-up resumes the session, edits the latest image, and files the result in
Drive as a new variant beside the previous one. The directory is removed when
the run is finished by hand or the app quits.

**Current:** implemented in `sandblock-code` (gateway, runner, Thumbnails tab)
and documented in `sandblock-skills`' `roblox-thumbnail-variant`. No Studio
plugin change: every capture it uses already restores what it touched.

## SB-025 — Agents upload every kind of asset through one tool

**Status:** Accepted

Agents could upload only images. Sounds, meshes, animations, and videos had to
be uploaded by hand in Studio or Creator Hub before an agent could use their ids.

`upload_assets` uploads local files of any type Roblox accepts and returns one
result per file. It is one tool, not one per type, for three reasons. Every type
takes the same path, an Open Cloud create-asset call followed by polling the
operation. A mixed batch is one call. And every extra tool adds context to
every session. The type comes from the extension; `assetType` is only needed
for a `.rbxm` that is an animation. `upload_local_images` is removed.

Images still upload through the upstream StudioMCP's `upload_image`. It uses
Studio's own sign-in, needs no key, and returns an id an `ImageLabel` can show.
Every other type uses the Open Cloud Assets API with an API key:

- Sandblock Code keeps one key per Roblox owner, user or group. When a key is
  added, Roblox's introspection endpoint confirms that it can write assets and
  names the owners it acts for. The key goes into the same keychain-backed vault
  as the Roblox accounts, and the renderer only ever sees a summary with the
  last four characters.
- The app sends the gateway the full set of keys as a process message. It does
  so when the gateway starts and whenever a key is added or forgotten. The
  gateway keeps them in memory only. A gateway the app did not start receives
  no keys.
- An asset belongs to the owner of the place the call targets, which the
  gateway looks up from Roblox's public place, universe, and game endpoints.
  Agents cannot choose an owner. If no place is connected, uploads work only
  when a single key is held.

Uploads run one at a time. Throttling and server errors are retried after 2, 4,
8, and 16 seconds, honoring `Retry-After`. A refused key is not retried. An
upload Roblox is still processing is reported as pending, with its operation
id, so that it is not uploaded twice. Audio and video count against Roblox's
upload quotas.

**Current:** implemented in `sandblock-code` (gateway tool, desktop key store,
Settings section). It has not yet been run against Roblox with a real key. No
Studio plugin change.


## SB-026 — Thumbnail lineage lives in Drive, and the board draws it

**Status:** Accepted

A variant was filed in Drive with no record of what it came from. Only the run
knew its base, and only until it was closed or the app quit, so nobody could
see which image a variant was made from or what had been tried along the way.

Each variant now records its parent in Drive:

- A variant's `parent` property is the Drive id of what it was made from. That
  is the base for a run's first image, and the image the previous turn filed for
  every later one, because a follow-up edits the run's latest image.
- What was asked for is stored in the file's Drive `description`, since a
  request is free text and a property is capped at 124 bytes. When the request
  is empty, the first line of the agent's reply is stored instead, because it
  names the axis the agent chose.
- A base the Roblox CDN serves is saved to Drive as `live` art before the run
  starts. A lineage then starts at a file, and that file does not expire the way
  a CDN link does.
- Images downloaded into Drive carry `src`, a hash of their bytes. The same
  image is stored once, so a tile saved by hand and then used as a base, or used
  as a base twice, is a single root.
- A variant keeps its base's shape. An icon's variants are icons.

The Thumbnails tab adds a **Board** view built with React Flow. Every image in
the library is a card. A card with a parent has an arrow from it, labelled with
the request, and lineages are laid out as trees. Images with no parent and no
child sit in a grid under the trees. A card is drawn square when its image is
square, whatever its stored shape says, because icon variants filed before this
change were stored as 16:9. A run in progress appears as a pending card under its
parent. Selecting a card shows it large with its request and parent. From there
you can start a new variant from the card or delete it. If a run is still open
and the card is its latest image, you can also ask that run for the next change.

Images pasted or dropped into a variant request, or into a follow-up, are
reference images for the change. The app checks their type and size, writes
them into the run's `references` directory, names them in the prompt, and
attaches them to the Codex message with `--image`. They are never filed as the
result.

Image bytes are cached on disk by Drive file id, along with a preview shrunk to
card width. The cache is correct only because the app never rewrites a file's
bytes in place: an edit is always a new file. The Drive client stays alive while
the connection is unchanged, so its access token and folder ids are not fetched
again on every call. The window shows the last listing at once while a new one
loads.
Card positions are kept per project in the window's local storage. They are a
display preference, and "Tidy up" lays the tree out again.

**Current:** implemented in `sandblock-code` (Drive client, variant handler,
Thumbnails board). Variants filed before this change have no parent and appear
in the board's grid. The app files every variant run's images itself, so a
variant run never sees this metadata.

Other agents, such as a game's Thumbnail artist in Paperclip, file their own
through three tools on a project's endpoint: `file_thumbnail` files an image
they made with its `parentId` and `note`, `list_thumbnails` finds the id of an
earlier image, and `file_live_thumbnails` files the store's current art as a
lineage root. The main process keeps the service account key and does the
filing through the runtime service (API 7, `/runtimes/{id}/thumbnails`). It
reads only files inside the game's repository or its Git worktrees, under
`~/Downloads/<projectId>-thumbnails/`, or saved by the gateway's own capture and
generation tools. A parent must be in the same project's library. Images filed
by agents carry `src` and are stored once. Tested against fakes; not yet run
against the real drive or from a Paperclip agent. No Studio plugin change.
The boilerplate's Thumbnail artist files each candidate this way instead of
attaching it to a task.

## SB-027 — Agents open Studio and work in disposable place copies

**Status:** Accepted — replaces [SB-004](#sb-004--v0-launches-the-main-roblox-place-only)
and the rule that a Studio opened by hand stays unconnected until someone clicks

SB-004 limited launching to the main place, and the plugin waited for a click
before connecting, so that a normal Studio launch stayed non-intrusive. Both
now block the work. An agent cannot open the place it needs. Several agents
cannot build in parallel either, because a place holds one Studio and every
agent's edits land in the same world.

Sandblock Code therefore launches Studio on any declared place, and the plugin
connects without a click. Sandblock Code decides when a Studio connects, and
the plugin asks it on load. A Studio connects when Sandblock Code launched it,
or when someone opened by hand a place that exactly one open project declares.
Automatic connection can be turned off per place on each machine. The four
agent tools that open Studio — `open_place`, `get_place_version`,
`open_place_copy`, `close_place_copy` — can be turned off per project.

An orchestrating agent can give each subagent a disposable copy of a declared
place at an exact version: the version is downloaded from Roblox and opened as a
local file, so copies of one snapshot run side by side. A copy is reached only
through its project's endpoint, syncs its place's Rojo tree, and is deleted when
it closes. A subagent brings its work back in one transfer of one grouped
instance. An optional setup script then puts each piece in place in the
destination, and the destination is left unchanged if that script fails.

The Roblox account already held for Creator Hub analytics downloads the
versions, from the main process only. The app still never passes a credential
to Studio.

[`STUDIO_LAUNCH_AND_PLACE_COPIES.md`](STUDIO_LAUNCH_AND_PLACE_COPIES.md) is
canonical for the behavior, the contracts, and the Roblox facts still to
validate.

## SB-028 — Agents download assets by id through one tool

**Status:** Accepted

Agents could see an image asset by id with `render_2d_asset_id`, but could not
get the file of any asset: a sound to trim, a mesh to inspect, a model to take
apart, an image to edit. Roblox has also refused unauthenticated requests to
`assetdelivery.roblox.com` since April 2025, so a plain download no longer
works.

`download_assets` is the reverse of `upload_assets`
([SB-025](#sb-025--agents-upload-every-kind-of-asset-through-one-tool)): one
tool for every type, a batch in one call, and one result per asset. It saves
each asset into a folder the agent names, or a temporary folder. The extension
comes from the file's own bytes, and the Roblox asset type is reported beside
the path, because a Model and an Animation are both `.rbxm`. A different file
already saved under the same name is kept unless the call asks to overwrite it.

It reads Open Cloud's Asset Delivery API (`apis.roblox.com/asset-delivery-api`)
with the keys Sandblock Code already holds for uploads:

- A key is still added only when it can write assets. Downloads also need the
  Legacy Asset API (`legacy-asset:manage`) on it; Settings says so, and a
  download Roblox refuses names the missing permission.
- The key of the targeted place's owner is tried first. Downloading changes
  nothing, so when Roblox refuses or does not find the asset, the other keys
  held are tried after it, for an asset private to another owner.
- The key goes to `apis.roblox.com` only, never to the CDN the delivery answer
  points at.

The Roblox account held for Creator Hub analytics is not used. Its cookie stays
in the main process, and a routine agent download has no reason to reach it.

**Current:** implemented in `sandblock-code` (gateway tool, Settings copy). It
has not yet been run against Roblox with a real key: the delivery answer's
shape (`location`, `assetTypeId`) and which assets a key may read are assumed.
No Studio plugin change.

## SB-029 — Each agent codes in a worktree and tests in a copy it serves

**Status:** Accepted — replaces [SB-014](#sb-014--no-git-worktrees-in-the-robloxrojo-workflow)

SB-014 kept worktrees out because Rojo and Studio are bound to one checkout.
SB-027 gave each agent its own Studio, but every copy still syncs the main
checkout's code, so agents cannot change code in parallel: they would share
one working tree, and none could test its code in Studio before it is merged.

Each worker agent now gets its own branch in its own worktree, and a place copy
whose Rojo session serves that worktree. The orchestrating agent owns the
lifecycle through MCP tools, `open_worktree_copy`, `list_worktrees`, and
`remove_worktree`, not a CLI command, for two reasons. One lifecycle stays on
one surface, so the app can refuse a second copy on a worktree and stop a
worktree's Rojo session with its copy. And a worker is kept off that lifecycle
by denying tool names, which a shell pattern cannot do.

Git is the only record of worktrees: every tool reads
`git worktree list --porcelain`, so nothing is saved and a restart loses only
the copies. Worktrees are never registered as projects, so the main checkout
remains the only project that declares the place, and auto-connect is unchanged.

The worker codes, tests, and commits. The orchestrator merges, then transfers
the worker's build into the real place, so code and world reach `main`
together after review. It closes the copy last, because closing deletes
whatever was not transferred.

Most projects do not need this, so the tools are listed only when a
per-project **Worktree copies** setting is on. It is off by default, and needs
Studio launch on. A game Sandblock Code creates, or whose agent team it sets
up, gets both turned on, since its boilerplate carries the team (2026-10-29).

[`WORKTREE_COPIES.md`](WORKTREE_COPIES.md) is canonical for the behavior and
the contracts.

**Current:** implemented in `sandblock-code` (desktop and gateway), tested
against a real Git worktree, not yet run on Windows or against Studio. The
plugin needs no change: it already syncs through the Rojo URL its start
answers.

## SB-030 — One library agent proposes reusable content, a human merges it

**Status:** Accepted — amends SB-001 and implements SB-011's library

The library that SB-011 searches had no home. The reusable pieces of earlier
games were scattered across their repositories, places, and skills: effects,
kits, systems, menus, sounds. A new game rebuilt them, or an agent dug through
old repositories by hand.

The library is a seventh repository, `sandblock-library`
(`git@ssh.git.shulkr.net:roblox/sandblock-library.git`). Each item is a folder
with an `item.json`. Text comes first: an effect or a kit is the script that
builds it. Binaries go to Git LFS as their original files, and Roblox ids are
recorded per owner, because an animation or a sound uploaded by one owner does
not play in another's game.

One agent writes it: the library agent, the Library Curator in the studio's
Paperclip company. A Paperclip routine wakes it once a day for every game whose
`main` moved, and a human can run it on demand. It never writes to a
game. It is outside the game pipeline: workers,
orchestrators, and reviewers only read the library. The agent proposes each
item as a merge request, and a human merging it is the promotion SB-013
requires.

GitLab enforces this. The agent's writing account is a Developer of the library
project only, and `main` is protected, so only Maintainers merge. Each game's
scans are logged in an issue of the library project, which is where the next
scan starts.

Games read the library through one search surface on the gateway, take an item
with one tool, and record what they took in `sandblock-library.json`, as they
record shared skills (SB-021). People browse it in a Library view in Sandblock
Code. Items carry tags in one form, and a pack groups pieces that belong
together. Games are not written as tags: the game an item came from and the
games that use it are derived. Every item that can be seen is rendered from its
own code in a scratch place (SB-031), never in its game's place, with the
gateway's existing capture tools.

[`ASSET_LIBRARY.md`](ASSET_LIBRARY.md) is canonical for the design. The
library's own README is canonical for the item format, and its `AGENTS.md` for
the agent's rules.

**Amended 2026-10-10: games read the checkout.** A game's agents read the
library as a git checkout, directly, not through gateway tools. The machine's
checkout (`$HOME/sandblock/sandblock-code-workspace/sandblock-library`, or
`SANDBLOCK_LIBRARY`) is updated with `git pull --ff-only` and searched with
`grep` and `jq` over the items' `item.json`. Paperclip runs agents without
permission prompts, so any agent reads it at that absolute path. Each game's
team gains a **Reuse scout**, under the Game designer. Once the Planner has
created the plan's tasks, and before the board confirms the plan, it
annotates each task with the item to start from (or none), and it does the
same for tasks added later. Workers take the item their task names and record
it in `sandblock-library.json`, whose format adds the game's `owner`. The
`library-reuse` skill in `sandblock-skills` holds the recipe. The one-writer
rule is unchanged: game agents only pull and read. The gateway's
`search_library`, `get_library_item` and `use_library_item`, and the Library
view, become **later, maybe**: they would be built only if reading the
checkout proves too slow or too loose.

**Current:** the GitLab project exists with LFS on. The service account and its
token, in `sandblock-code/.env`, are set up, and `main` is protected. The
repository's layout, schema, and agent rules are written. `main` holds 30 UI
items (`ui/*`): the cartoon menu kit and the 27 items built on it, plus two
standalone components. The Reuse scout and the workers' procedure are in the
boilerplate's `paperclip/` and in Throw a Weapon's, and have not yet run on a
plan. No tool or view exists, and the games token reaches no game until the
games move into `roblox/games`.

## SB-031 — Scratch places: blank Studios outside every project

**Status:** Accepted — extends [SB-027](#sb-027--agents-open-studio-and-work-in-disposable-place-copies)

Every Studio an agent could open belonged to a project: a declared place, or a
copy of one. Some work must not touch any game. The library agent renders an
item to propose it, and opening a game's place, even as a copy, would expose
the game's world to an agent that only needs the item. A copy also needs the
game's place declared with its PlaceId, and a Roblox account that can download
it.

Sandblock Code therefore serves `/scratch/mcp`, an endpoint bound to no
project. It opens Studios on a blank place, or on a place file the caller
built, such as a `rojo build` of a game's code. These are scratch places,
identified like copies by a ticket in their file name. The endpoint offers the
Studio tools that act in one place, including captures and uploads (which name
their owner), and reaches nothing else. No project endpoint reaches a scratch
place. That isolation keeps SB-018 intact for every game.

[`STUDIO_LAUNCH_AND_PLACE_COPIES.md`](STUDIO_LAUNCH_AND_PLACE_COPIES.md#scratch-places)
is canonical for the behavior.

**Current:** implemented in `sandblock-code` (the gateway's scratch scope,
endpoint, tools and upload `owner`; the runtime service's routes, API version
6; the copy manager) and in `sandblock-studio-plugin` (connecting a scratch
place without a project or Rojo). It is tested on both sides. In Studio, on
Windows, a blank scratch place opens and connects by itself; renders,
uploads and caller-built place files are not validated yet.

**Amended 2026-11-24: saved versions of declared places.** A session outside
a game's repository has no project endpoint, so it could not open a copy of the
game's place, only a blank place or a file it built, which never holds the
game's world. `open_scratch_place` therefore also takes `project`, `place` and
`version`: the app downloads that saved version through its account, as it
does for a copy, and opens it as a scratch place. It stays a scratch place: no
Rojo, no transfers out, the scratch endpoint only, the four scratch slots.
Only places a registered project declares can be opened this way, and that
project's Studio launch setting applies; its window need not be open. Runtime
API 16. Implemented on the `sandblock-code` branch
`feat/scratch-published-version`, not merged, not validated in Studio.


## SB-032 — A game's agent team is a Paperclip company the game carries

**Status:** Accepted — amends [SB-029](#sb-029--each-agent-codes-in-a-worktree-and-tests-in-a-copy-it-serves)

> Superseded in part by [SB-042](#sb-042--the-conductor-runs-every-game-paperclip-is-dropped) (2026-11-02):
> a new game's team is the Sandblock Conductor's, not a Paperclip company, and
> the boilerplate no longer ships `paperclip/`. What follows is history, and
> still describes the companies that remain on Paperclip.

The [pipeline](AGENT_GAME_PIPELINE.md)'s agents ran as subagents of one
Claude Code session. Nothing outlived the session: not the tasks, not who was
doing what, not the human checkpoints, which were turns of a conversation. And
every game set its team up again by hand.

Each game now runs its team in [Paperclip](https://github.com/paperclipai/paperclip),
an open-source orchestrator installed on the machine (in WSL, bound to
loopback), as one Paperclip company named after the game. The team is defined
in the game's repository, in `paperclip/`, a company package that every game
inherits from `sandblock-game-boilerplate`: one Lead dev and the pipeline's
agents, their instructions, and their configuration. The game's
`scripts/paperclip-team.sh` imports it and, on every later run, brings Paperclip
back in line with it, so the team is written once, replicated per game, and
versioned with the game. One company per game, because Paperclip imports a team
from a repository only as a whole company (team packages are reserved to its
own catalog). This also gives each game its own task prefix, budget, and
history.

- Every agent is Claude Code (Paperclip's `claude_local` adapter on its CLI
  engine) working in the game's repository. It wakes only for work assigned to
  it, except the Lead dev, which also wakes every 5 minutes as a safety net:
  a lost event once left the whole team stopped.
- A worker's task runs in a worktree Paperclip creates from the local `main`,
  under `<repo parent>/.worktrees/<repo>/`, beside Sandblock Code's own. The
  worker then opens its own copy with `open_worktree_copy` on its branch:
  Sandblock Code counts any worktree of the repository, so it reuses that one.
  **This amends SB-029:** a worker may call `open_worktree_copy` for its own
  branch. Merging, transferring, and closing a worker's copy stay with the
  Lead dev. Paperclip owns the worktree it made: the Lead dev closes the task's
  execution workspace in Paperclip, which removes the worktree and the branch,
  and nobody calls `remove_worktree`, since removing a worktree Paperclip still
  tracks fails that task's run.
- One agent per trade, each with its trade's skills: an Art director, then a
  Modeler, a Map builder, a UI designer, a VFX artist, an Animator and a Sound
  designer for the assets, beside the Coder, the Reviewer and the Balancer.
  A Reuse scout (on Haiku, without Studio tools, edits or git writes) annotates
  the plan's tasks with the library items to start from before the board
  confirms the plan (SB-030, amended 2026-10-10). Then a Design challenger
  (on Opus, without Studio tools, edits or git writes) has the board answer,
  in one batch, every question that changes what the plan builds
  ([SB-037](#sb-037--a-design-challenger-asks-the-board-once-and-every-agent-reads-the-roblox-dna),
  2026-10-10).
- The team is organized in departments: the art trades and the Thumbnail
  artist report to the Art director, the Planner, the Reuse scout, the Design
  challenger and the Balancer to the Game designer, and those two leads, the Coder and the Reviewer to the Lead dev
  (the Store copy agent was removed by
  [SB-033](#sb-033--the-store-page-is-a-file-in-the-game-published-with-the-connected-account)). A lead checks its department's work before the Lead
  dev merges it.
- The trades meet in the task tree, not the org chart: one Paperclip issue
  per feature, one task under it per trade, blocked on the sibling tasks it
  needs, and the feature lists the names its tasks agree on.
- A code task whose whole check is headless is labelled `no-studio`: its
  Coder works in its worktree and opens no copy, so it stays outside the four
  live copies and starts once its blockers are done, without waiting for its
  wave (at most four at once). The Lead dev brings it in with a merge and a
  test of the real place.
- The split between roles is enforced per agent by `--disallowedTools` on the
  `mcp__roblox-studio__*` tool names.
- Paperclip runs Claude with `--strict-mcp-config`, so an agent sees only the
  MCP servers it is given: the game's `.mcp.json`, which each agent names, and
  Paperclip's own. The user's claude.ai connectors are not there; the GDD's
  Notion is reached through a Notion connection in Paperclip.
- Only the Project manager talks to the board, which follows the team in
  Discord (`sandblock-discord-bot`). It runs on Haiku, several runs at once,
  without Studio tools, edits or git writes; the Lead dev reports to it. Every
  other agent brings its questions to its superior as a question issue (a
  child assigned to it), never as a card addressed to an agent: Paperclip
  cancels the run of an agent woken on an issue it is not assigned to.
  Department leads bring up what they cannot settle, and the Project manager
  asks the board with its own card. The four human checkpoints go straight to
  the Project manager.
- Paperclip 2026.1005.0 loses the wake-up of a hand-off made at the end of a
  run. The machine's watchdog (`sandblock-paperclip`, "Watchdog") wakes the
  assignee of a task left without a run 90 seconds after its hand-off.

The game's [`paperclip/README.md`](../sandblock-game-boilerplate/paperclip/README.md)
is canonical for the team, its rules, and how a wave runs on Paperclip.

**Current:** the package and the script are in `sandblock-game-boilerplate`,
tested against Paperclip 2026.1005.0 on a disposable game: import, idempotent
update, and a worker task realized in its own worktree. Not yet run on a real
game, against Studio, or through a whole wave. Games created before it do not
have it: copy `paperclip/` and the script into them. Since
[SB-036](#sb-036--a-new-game-comes-with-its-agent-team-and-its-discord-channel),
Sandblock Code runs the script when it creates a game, with `--json`: the
progress lines go to stderr and stdout carries one object (`companyId`,
`companyName`, `created`, `projectId`, `projectName`,
`projectManagerAgentId`, `leadDevAgentId`, `agents`, `changes`, `dryRun`),
which the app records in `.sandblock-code.json`. Without `--json` it prints
as before.

## SB-033 — The store page is a file in the game, published with the connected account

**Status:** Accepted

The team makes the game's name, description, icon and thumbnails, but nothing
put them on Roblox: the Store copy agent handed its text back in an issue, and
the art stayed in the Drive library.

The store page is declared in the game's repository, in `roblox-store.yml` at
its root, beside the images it names:

```yaml
title: Throw a Weapon
description: |
  Throw anything at anyone.
icon: store/icon.png
thumbnails:          # in display order, 10 at most
  - store/thumbnails/01-hero.png
  - store/thumbnails/02-boss.png
```

- Proposing a change is editing the file and committing it, so the store page
  is reviewed like code, and the diff is what a human approves.
- Publishing compares the file with the live page and sends only what differs.
  A key left out is not managed; `thumbnails`, once present, is the whole list,
  so a live thumbnail it does not name is deleted. Roblox re-encodes images, so
  Sandblock Code remembers which bytes became which thumbnail, per project on
  the machine, and does not upload an unchanged image again.
- It is written with the Roblox account connected in Sandblock Code, the one
  the Creator Hub tools read through, on the endpoints the Creator Hub itself
  uses: the root place's configuration for the title and description, and the
  game's icon and thumbnail endpoints. Open Cloud was set aside: its icon and
  thumbnail routes are experimental, meant for translations, and need a key
  with extra scopes. The cookie stays in the app's main process.
- Agents reach it through two tools on the project's endpoint,
  `preview_store_page` and `publish_store_page`; the app's settings have the
  same preview and a Publish button.
- A per-project **Store page** setting, this machine's and off by default like
  the Creator Hub tools, gates it. Off, the tools are neither listed nor
  routed, and the runtime service refuses the routes (API 8). A game
  Sandblock Code creates, or whose agent team it sets up, gets it turned on
  (2026-10-29): only the Art director may publish, and only once the board
  confirms. Creator Hub analytics stay off until someone turns them on.

The Drive library stays where candidates and their lineage live
([SB-026](#sb-026--thumbnail-lineage-lives-in-drive-and-the-board-draws-it));
the images chosen for the store are copied into the repository.

On a game's Paperclip team
([SB-032](#sb-032--a-games-agent-team-is-a-paperclip-company-the-game-carries)),
the **Art director owns the store page**: it writes the name and the
description, chooses the icon and the thumbnails among the Thumbnail
artist's, and is the only agent allowed `publish_store_page`. The Store copy
agent is removed. Publishing waits for the Lead dev's merge, since the app
reads the file in the main checkout, and for the board's confirmation,
which reaches the board through the Lead dev.

**Current:** implemented in `sandblock-code` (`desktop/electron/storePage.ts`,
`robloxStore.ts`, `src/tools/storePage.ts`, the Store page row of a project's
settings), tested against a fake Roblox. Not yet run against a real game, so
the Roblox endpoints are unverified. The Art director's store page work is
in `sandblock-game-boilerplate`'s `paperclip/`; games created before it do
not have it.

## SB-034 — An agent may ask for a new Roblox game; a human creates it

**Status:** Accepted

An agent setting up a game needs a Roblox game to work in, and so far only a
human could make one, from a project's settings
([SB-018](#sb-018--a-project-declares-the-places-its-agents-may-reach)). But
Roblox has no way to delete a game: every creation is permanent, and an
agent looping on a failed step could leave a trail of them on the studio's
account. So an agent may only *ask*, and every safeguard sits in the app's
main process, where the cookie already is:

```bash
sandblock-code roblox create-game --name "Neon Drift" --owner group:77 [--repo .] [--json]
```

- The command posts the request to the runtime service
  (`POST /roblox/game-requests`, API 9) and waits for its outcome
  (`GET /roblox/game-requests/{id}?wait=<s>`), starting the app first when
  it is not running. It never sees a cookie, and no route, flag or tool can
  approve a request or change what is allowed.
- The app refuses at once, in this order, unless: **Allow agents to request
  new Roblox games** is on (off by default); the owner — a connected
  account, `user:<userId>`, or one of its groups, `group:<groupId>` — is
  checked in Settings (none is by default); fewer than the **daily quota**
  of approved attempts happened in the last 24 hours (3 by default, 10 at
  most); the name is 1 to 50 characters with no control or invisible
  character; and, with `--repo`, the repository is a registered project
  with no published place. Those three settings live on the machine, in
  Settings › Agent game requests, and change from there only.
- Then a **human** answers a native dialog, brought to the front, naming the
  owner, the name, the project and the quota used. Its default and cancel
  button is **Refuse**, so Enter, Escape or closing it refuse; unanswered
  after two minutes it is refused. One request waits at a time; another is
  answered `busy`.
- The game is created **private from the Baseplate** through the same
  function as the settings form, which re-runs the account and project
  checks. It is created with **Team Create** on, so the place saves itself
  to Roblox and the agent team's copies open the latest transfers, and with
  **Studio access to API services** (data stores in a Play) and the **mesh
  and image APIs** (EditableMesh, EditableImage) on (2026-10-29). Each is
  its own request: one Roblox refuses (the mesh and image APIs can want an
  ID-verified account) leaves the game created and the others on, and the
  outcome says what to turn on in Studio's Game Settings. With `--repo` it
  becomes the project's main place and universe, as the form does. Nothing else can be asked for: an unknown field is
  refused rather than ignored.
- Every request carries an **idempotency key**, `--request-id`, by default
  derived from the owner, the name and the repository. A request a human
  answered, or that reached Roblox, is stored with its outcome on the
  machine, and the same key returns it instead of asking or creating again,
  after a restart too. A creation is stored before it leaves for Roblox, so
  an app that stopped mid-way reports "may exist", never "never happened".
  A key reused for another request is refused.
- Every request, whatever its outcome, is written to the Activity log; the
  latest stored ones show in Settings.

The command exits with one code per outcome: 0 created, 3 refused by a
human, 4 timed out, 5 not allowed by policy, 6 Roblox error (the game may
exist), 7 app unreachable, 8 busy, 2 usage, 1 anything else.

Approving from Discord, when nobody is at the screen, is
[SB-035](#sb-035--a-roblox-game-request-can-be-answered-from-discord).

**Later:** an MCP tool for the same request, and adding places to an
existing universe. Each would go through the same policy and leave the
human's approval where it is.

**Current:** implemented in `sandblock-code`
(`desktop/electron/robloxGameRequests.ts`, `createGameFor` in
`robloxGames.ts`, the routes in `runtimeApi.ts`, the dialog in `main.ts`,
`scripts/robloxGameRequest.mjs`, Settings › Agent game requests), tested
with a fake Roblox and fake dialogs. Not yet run against Roblox or with the
real dialog on Windows.

## SB-035 — A Roblox game request can be answered from Discord

**Status:** Accepted

[SB-034](#sb-034--an-agent-may-ask-for-a-new-roblox-game-a-human-creates-it)
asks a human in a dialog on the screen, and an agent working while the
human is away gets nothing but a timeout. The human's surface away from the
screen is Discord ([AUTONOMOUS_STUDIO.md](AUTONOMOUS_STUDIO.md#discord)),
so `sandblock-discord-bot` becomes the app's **remote approver**. Nothing
else changes: the same policy, the same one request at a time, the same
creation path, and every approval stays a deliberate act of an allowlisted
person.

- **First answer wins.** A pending request is answered by the native
  dialog *or* the remote approver; the first answer closes the other (the
  dialog is aborted; the bot finds the request no longer pending). The
  outcome, the state file and the Activity log record who decided:
  `app`, or `discord:<userId>/<username>`.
- **A longer wait with the bot.** While the bot polls (an authenticated
  call in the last 30 seconds), a new request waits ten minutes
  (`REMOTE_APPROVAL_TIMEOUT_MS`) instead of two: a phone notification takes
  time. The command's default `--timeout` (660 s) outlasts it. With the bot
  connected, a dialog that fails to show is no refusal: Discord can answer.
- **The approver key.** The approver routes of the runtime service (API 10:
  `pending`, `{id}/decision`, `recent`, `owners`, `settings`) want
  `Authorization: Bearer <key>`, compared in constant time. The app
  generates the key (32 random bytes) and writes it to
  `roblox-approver.key` in its userData — on Windows
  `%APPDATA%\sandblock-code\`, which the bot reads from WSL as
  `/mnt/c/Users/<user>/AppData/Roaming/sandblock-code/roblox-approver.key`.
  It is never logged, never returned by a route or an IPC channel, and the
  renderer can only rotate it (Settings › Agent game requests); the bot
  reads the file on every call, so a rotation needs no restart. A missing
  or wrong key is a `401` that says nothing about the key, logged at most
  once a minute. The routes that only ask stay unauthenticated, as in
  SB-034.
- **What the key is worth.** It is a same-user secret. It stops an agent
  from approving by accident or in passing — the unauthenticated routes and
  the command line still cannot decide — but a process of the same Windows
  or WSL user that sets out to read the file can. Hence **tamper
  evidence**: the bot records in its state file every decision and every
  settings change it sends, *before* sending, and watches `recent`. Any
  decision or change attributed to Discord that it did not send is posted
  in the channel as a loud warning to the authorized people, with the
  advice to rotate the key. Changes made in the app are announced too.
- **In Discord.** The card goes in `#studio` (the channel bound to Sandblock
  Labs, `robloxGameRequests.channel`), in its own thread like every
  decision, and pings the authorized people: game name, owner (account or
  group), requesting repository, quota used, expiry, and "⚠️ Irréversible :
  Roblox ne permet pas de supprimer un jeu". Its buttons follow the rules
  of every decision (prod server, that channel or its thread, a person on
  `prod.authorized`). **Approving takes two steps**: "Créer sur Roblox"
  only answers with an ephemeral "Confirmer la création de … ? C'est
  définitif." whose "Oui, créer" expires with the request; refusing is one
  click and an optional reason. The card is then edited for every ending —
  approved and created (universe, start place, Creator Hub link), refused
  here or in the app, timed out, refused by the rules after approval,
  Roblox error — and its thread archived.
- **Settings from Discord.** `/roblox-requests` (registered in the prod
  server only, same authorization): `status`, `enable`, `disable`,
  `allow-owner`, `disallow-owner` (autocompleted from the owners the
  connected accounts reach), `quota <1-10>`. `enable` and `allow-owner`
  take the same two-step confirmation. Only an owner a connected account
  reaches can be allowed. Every change is said publicly in the channel and
  lands in the Activity log with its author; Settings shows the last
  change and who made it.

On approval the SB-034 path runs unchanged, and it now re-checks the switch,
the owner and the quota, since any of them can change during a ten-minute
wait.

**Current:** implemented in `sandblock-code` (`approverKey.ts`, the remote
side of `robloxGameRequests.ts`, the API 10 routes in `runtimeApi.ts`,
Settings › Agent game requests) and `sandblock-discord-bot`
(`robloxRequests.ts`, `robloxController.ts`, `robloxApp.ts`,
`robloxDiscord.ts`, the `robloxGameRequests` config section), tested with
fakes on both sides. Not yet run against the live app, Discord, or
Roblox.

## SB-036 — A new game comes with its agent team and its Discord channel

**Status:** Accepted — amends [SB-018](#sb-018--a-project-declares-the-places-its-agents-may-reach) and [SB-032](#sb-032--a-games-agent-team-is-a-paperclip-company-the-game-carries)

> Superseded in part by [SB-042](#sb-042--the-conductor-runs-every-game-paperclip-is-dropped) (2026-11-02):
> the team step (`paperclip-team.sh`, `sandblock-code team`, Settings › Agent
> team) is gone, replaced by adding the game to the Conductor. The single path
> through `POST /projects`, the failed-step rule and the existing-game check
> stand. The Discord channel driven by a Paperclip company stands only for
> the companies still on Paperclip.

Creating a game made its repository and its GitLab project, but its agent
team and its Discord channel were set up by hand: run the game's
`scripts/paperclip-team.sh`, look up the company, its Project manager and
its project, create a channel, copy its permissions, add a binding to the
bot's config, restart the bot. That was done for Heaven To Hell, and it
needs someone at the screen; the studio is run from a phone and Discord.

Now the game's creation sets up both, and it can be started from a shell:

```bash
sandblock-code new --name "Throw a Weapon" --gdd GDD.md [--parent <dir>] \
  [--universe <id> --place <id>] [--json]
sandblock-code team [<repo>] [--json]
```

- **One path.** The launcher's New game form and `sandblock-code new`
  (`POST /projects` on the runtime service, API 11, which starts the app
  first like the other commands) run the same steps in the app: the
  repository from the boilerplate, its GitLab project, the existing Roblox
  game if one is given, then the **agent team**. The default parent is the
  folder the registered games live in. A Markdown GDD's local images are
  copied under `docs/gdd/` and its links rewritten.
- **The team step** runs the game's own `scripts/paperclip-team.sh --json`
  in WSL, after pointing the agents at the project's MCP endpoint
  (`.mcp.json`), and records what it answers in `.sandblock-code.json`:
  `paperclip: {companyId, companyName, projectManagerAgentId,
  leadDevAgentId, projectId, syncedAt}`. The ids are this machine's
  Paperclip's. The app never talks to Paperclip itself: the script stays
  the one contract with it. The app then commits `.sandblock-code.json` and
  `.mcp.json` locally, since the team's workers run in worktrees made from
  the local `main`.
- **A failed step loses nothing.** Once the repository exists it is
  registered whatever happens next; a failed GitLab, Roblox declaration or
  team step is reported beside it (`new` exits 9), and the team step is
  retried on its own with `sandblock-code team` or Settings › Agent team.
  It is idempotent: the script finds the company by the game's name and
  changes only what differs. A game without the script (older than
  SB-032), or whose script predates `--json`, is told so.
- **An existing Roblox game, by id (amends SB-018).** `--universe` and
  `--place` declare a game that already exists — typically one a human just
  created through [SB-034](#sb-034--an-agent-may-ask-for-a-new-roblox-game-a-human-creates-it)
  — as the main place and universe. These ids are typed, which SB-018
  avoided, so they are checked first, read-only and without a cookie, and
  refused before anything is created unless the place belongs to that
  universe and the universe is owned by a connected account or one of its
  groups. A typo then lands on nothing, and somebody else's game is refused.
  Nothing is ever created on Roblox by this command.
- **The Discord channel** is the bot's job, driven by Paperclip rather than
  by the app: the bot, which polls Paperclip, sees a **game company** with no
  channel bound, opens `#<game-slug>` in the prod server — in the template
  game channel's category, with its permission overwrites, limited to what
  the bot may grant — binds it to the company, its Project manager and its
  project, and posts a welcome in French naming the game and its project
  manager. A game company is one whose head agent is the boilerplate's
  Project manager (Paperclip slug `project-manager`); Sandblock Labs has
  none and is excluded in the config, archived companies are skipped.
- **Never a second channel.** The bindings the bot makes live in its state
  file and are merged with `config/bot.json`, which it never rewrites; the
  config wins. The channel's topic carries `company <id>`, so a channel
  opened just before a crash or a lost state file is found again. A failure
  (the bot lacks Manage Channels, a channel of that name exists) is logged
  and posted in `#studio` once, then retried with a doubling wait; `#studio`
  hears when it finally works. The invite now asks for Manage Channels: a
  bot invited before needs to be invited again.

**Current:** implemented in `sandblock-code` (`newGame.ts`,
`paperclipTeam.ts`, `existingGame.ts`, the GDD's images in
`projectCreate.ts`, the API 11 routes in `runtimeApi.ts`,
`scripts/projectCommands.mjs`, Settings › Agent team),
`sandblock-game-boilerplate` (`scripts/paperclip-team.sh --json`) and
`sandblock-discord-bot` (`autoChannels.ts`, `autoChannelsDiscord.ts`, the
`autoChannels` config section). Tested with fakes: a fake team script and
Roblox in the app, a fake Paperclip API and CLI for the script, a fake
Discord and Paperclip for the bot. Not yet run against the live app,
Paperclip, GitLab, Discord or Roblox.

## SB-037 — A Design challenger asks the board once, and every agent reads the Roblox DNA

**Status:** Accepted — amends [SB-032](#sb-032--a-games-agent-team-is-a-paperclip-company-the-game-carries)

Two gaps showed on Throw a Weapon's first plan. The plan went to the board
with the GDD's open questions scattered across tasks (`design-call`) and
nobody asking them, while the board answers from a phone in Discord and
prefers one batch it can answer by copying recommendations and editing a few
("ok pour tout sauf 3 et 7"). And nothing told the agents what makes a
Roblox game a Roblox game (a phone, a 10-year-old, friends in the server, a
minute to convince), so a plan could be complete and still not be a Roblox.

- **`roblox-game-dna`**, a shared skill (`sandblock-skills`), holds that: a
  short `SKILL.md` (the ten commandments and the rules that change decisions,
  under 250 lines) that every agent reads at the start of every run (the
  team's rule 1, and each role's `AGENTS.md`) and every non-Paperclip session
  (the game's `CLAUDE.md`), and `references/` for the long version, each
  role's rules, the challenger's questions and the sources. It complements
  `roblox-game-conventions`, `roblox-luau-knit`, `game-balancing` and
  `roblox-thumbnails` and repeats none of them. Each role's `AGENTS.md`
  carries a short Roblox block.
- **A Design challenger** joins the design department (reports to the Game
  designer), with the `design-challenge` skill. The Planner creates its
  `Challenge · plan` issue with the `Reuse · plan` one, blocked on it, and
  waits on both. The challenger reads the GDD with the draft plan and its
  reuse annotations, and sorts what it finds: values the GDD leaves to tune
  are the Balancer's and never asked; only what changes a task goes to the
  board; minor points become assumptions decided by its recommendation. It
  writes one batch in French (grouped by feature, numbered by impact, each
  question with the tasks it changes and a recommendation, then a copy-paste
  answer block pre-filled with the recommendations), which the Project
  manager posts to the board unchanged as a hand-off issue and whose reply it
  brings back verbatim. Partial answers are accepted; the challenger asks
  once more only for what is left, then takes its recommendation « par
  défaut » and the plan's card names those.
- **The GDD's "Design calls made after GDD approval" section is the single
  home of the answers**, numbered `DC-<n>`. One writer per file: the Game
  designer writes them (it checks the challenger's final list against the
  board's words), the Planner then adjusts the tasks and gives each one
  acceptance criteria citing GDD sections and design calls, never copying
  them. Only then does the board confirm the plan.
- It runs on Opus: sorting what changes the build and recommending answers
  the board copies as they are is judgement, and it runs about once per plan.
  Tasks added later go through it only when they raise a new question.
- `grill-design` stays the one-question interview; `design-challenge` is a
  separate skill because its input (a whole GDD and plan), its output (one
  batch with an answer block) and its reader (a phone) differ.
- The Discord bot posts a long Project manager comment, and a long hand-off
  description, in full, split into messages of at most 2,000 characters at
  paragraph boundaries, code blocks kept whole or split into valid blocks.

**Current:** written 2026-10-10 in `sandblock-skills` (`roblox-game-dna`,
`design-challenge`, `to-tasks` and `grill-design` updated),
`sandblock-game-boilerplate` and Throw a Weapon's `paperclip/` and
`.claude/skills/`, and `sandblock-discord-bot`; not yet run on a plan.
**Target:** Throw a Weapon's current plan (THR-3) goes through it before the
board confirms it. **Later:** the game-feel and genre-playbook references of
`roblox-game-dna`, still being researched, replace their stubs.

## SB-038 — A playtest review is recorded in Sandblock Code and goes to the game's project manager

**Status:** Accepted — complements [SB-032](#sb-032--a-games-agent-team-is-a-paperclip-company-the-game-carries)
and [SB-036](#sb-036--a-new-game-comes-with-its-agent-team-and-its-discord-channel)

> Superseded in part by [SB-042](#sb-042--the-conductor-runs-every-game-paperclip-is-dropped) (2026-11-02):
> a new game has no Paperclip team to send the review to. The delivery below,
> a Paperclip issue for the project manager, applies to the games still on
> Paperclip; its Conductor equivalent is not described here yet.

The board plays each build and has a lot to say about it, faster spoken
than typed, and most of it is about what is on screen at that moment. Typed
from memory into Discord afterwards, the feedback loses where and when.

- **Sandblock Code records it**, from the game's window, page **Reviews**:
  the chosen screen or window (Roblox's own window first) with the
  microphone, a microphone level to catch a muted one, and a global shortcut
  (`Alt+Shift+R`) that stops from inside the game. The app is the place
  because it runs on Windows beside Roblox and already knows the game's
  Paperclip team (`.sandblock-code.json` › `paperclip`). Discord stays the
  surface where people decide; this one only feeds the project manager.
- **The recording stays on the machine**, in the app's userData
  (`reviews/<id>/`: the WebM video, a still every 2 seconds, the record).
  Nothing goes into the game's repository.
- **Gemini turns it into feedback**: the video goes through the Files API
  (deleted after) to a Flash model (`gemini-3.6-flash`, `GEMINI_REVIEW_MODEL`
  to change it), with the `GEMINI_API_KEY` of the app's `.env`. It returns a
  summary, the transcript and one item per distinct piece of feedback: time,
  kind (bug, ux, design, art, audio, performance, monetization, other),
  severity (blocker, major, minor, idea), title, detail located by what is on
  screen, and the reviewer's words. Feedback comes from the voice; the
  picture locates it, and adds only an obvious on-screen error.
- **The reviewer checks it before it goes**: keep or drop each item, fix a
  title, a kind or a severity, add a note.
- **Sending creates one Paperclip issue** in the game's company, assigned to
  its project manager (which wakes it), in its project, priority high,
  written in French. Its description tells the project manager what to do —
  turn each item into a task for the department it concerns, blockers and
  majors first, ideas to the backlog unless they touch the GDD — then holds
  the note, the summary, the kept items and the transcript. The still of each
  kept item is attached, and the video when it fits Paperclip's 10 MB
  attachment limit; the description also gives the review's folder as an
  agent in WSL reaches it.
- No game's `paperclip/` changes: the instructions travel in the issue, so
  every team set up before this works as it is.

**Current:** written 2026-10-13 in `sandblock-code`
(`desktop/electron/playtestReview.ts`, `desktop/renderer/src/reviews*.ts*`),
unit-tested; not yet run in the Windows app against a live Gemini and
Paperclip. **Later:** the project manager answering in the game's Discord
channel (the bot relays only issues bound to a thread today); markers dropped
with a shortcut while playing.

## SB-039 — A hero character is built from its picture, in one run, and judged until flawless

**Status:** Accepted — amends [SB-032](#sb-032--a-games-agent-team-is-a-paperclip-company-the-game-carries)

Throw a Weapon's bosses came out boxy, while the same bosses built in the
build-tests lab (SumoBoss, OniBoss, ShogunBoss, October 2026) came out
clean from one prompt each. The model was the same (Opus). The way the
work was organized was not:

- **The reference.** The lab worked from the user's own picture, measured
  on a pixel grid. The team's Modeler followed the Art director's generated
  concept sheet, which had cut the limbs into blocks.
- **The scope.** The lab built one boss in T-pose, then its rig, effects
  and animations, in one session. The team's task held the boss, its
  minion, its weapon, the rig, six hit boxes and the attachments. Red
  Shogun and The Butcher took 19 minutes each, against about 3 hours for
  the lab's Shogun alone.
- **The judgement.** The lab's agent found its own faults over 5 to 7
  Blender passes. The team's worker loop said "build what the brief says"
  and hand it over with a screenshot. The review checked that the features
  were present: the Art director approved The Butcher in 73 seconds.
- **Paperclip never resumes a session.** A task handed back starts a fresh
  Claude session (wake reason `issue_assigned`). Paperclip 2026.1005.0 also
  puts the run's own instructions path into the prompt bundle key, so the
  CLI adapter refuses every saved session. Of Throw a Weapon's 1,707
  `claude_local` runs between 2026-10-07 and 2026-10-14, none resumed. A
  chain of trades or of review rounds rebuilds from files what its first
  run knew.

So:

- **Every worker judges visible work until it is flawless**, as a new step
  of "How a worker works" (boilerplate `paperclip/README.md`). It compares
  the work with its reference at the same angle and with close-ups, fixes,
  and looks again, for as many passes as that takes; there is no fixed
  count. The hand-off carries the final side by side and the pass log, and
  the Art director sends back visible work that lacks them. No defect quota:
  with the right reference and approach the first pass can be right.
- **The GDD's own picture is the shape reference.** A concept drawn from it
  tells the material, scale and mood only (Art director, Modeler).
- **A hero character** (a boss, the mascot) is one 🧊 task labelled `hero`.
  The Modeler takes it through every stage in a single run: the model in
  T-pose with its weapon as its own Model, then the rig, pose, hit boxes
  and attachments, then its own effects, then its animations. It commits
  and comments after each stage, so a run that dies can be resumed from
  files. It hands the task over once, and the Art director may send back
  one stage by naming it. Minions and game-wide effects stay tasks of
  their own trades. The Planner, `to-tasks`, the Animator and the VFX
  artist say so.
- **`stud-models` §1c** holds the lab's method for hero characters: the
  original picture measured on a grid, T-pose first, its own module, no
  plain box (body profiles, plates bent on them, raycast straps, rounded
  cloth), face rules, close-up sheets, and the lab's three bosses as
  worked examples.

**Current:** written 2026-10-14 in `sandblock-game-boilerplate`
(`paperclip/`, the `hero` label in `scripts/paperclip-team.sh`) and
`sandblock-skills` (`stud-models` 1.2.0, `to-tasks` 1.1.0). Not yet run on a
game; Throw a Weapon's team still has the previous instructions until its
`paperclip/` is updated. **Later:** session resume in Paperclip, which needs
the prompt bundle key fixed and the Art director's hand-back routed through
Paperclip's review stages (`execution_changes_requested`).

## SB-040 — The sound designer listens through tools, and every game has one sound

**Status:** Accepted

The VFX artist got good once it could look at its own work (frozen-frame
captures), drew its textures with one hand (`make-sprites.py`) and borrowed
from a library it could search (the AuraLibrary catalog). The sound designer
had none of that. A survey of the eight repositories with sound work
(2026-10-29) found:

- **No agent had heard a sound it picked.** Every choice came from an asset's
  name or description; every game's docs say a human listening pass is owed.
  The user's complaints were the ones that follow: a sound that is not what
  its name says, or plays 2 s late, warnings and power-ups that sound
  symbolic instead of designed, levels by accident, clips cut dead.
- **Every game drew from the same few sounds, and no game from one family.**
  `cartoon_pop` is in 5 games, the same ProSoundEffects bells and impacts in
  3 each. Inside one game, each event was picked alone, so one game mixed a
  pizzicato bed, a synth bell, a realistic cash register and a cartoon
  slide whistle. That is what "made by AI" sounds like.
- **Each game rebuilt its own tools** (loudness solving in Punch to Escape,
  level classes in Heaven to Hell, a Volume cap in Totally Normal Obby) and
  its own playback code.

So a new shared skill, `sound-designer` (`sandblock-skills`), gives the
trade what the VFX artist has:

- **Ears.** `listen.py` measures every sound (loudness and its loudest
  400 ms, silence before it, attack, tail, cut ends, phone-speaker loss,
  frequency bands, pitch, key and tempo) and draws a waveform over a
  log-frequency spectrogram for the agent to look at. Two local models run on
  CPU: an AudioSet tagger says what the sound is and catches speech or music
  inside an effect (a rip), and CLAP ranks candidates against a description
  or a reference. They narrow choices; they do not replace the user's ear.
- **The Roblox sound first.** The user's call on the first kits (temple
  blocks, tings and switch clicks tuned to a key, 2026-10-29): "c'est très
  nul et pas dans le thème de Roblox, il faudrait plus chercher des sons déjà
  existants et utilisés par tous afin de faire une librairie de cela". So the
  everyday sounds (click, hover, coin, level-up, purchase, error, whoosh…)
  come from a **standard library** of what Roblox games already use, by
  category: Roblox's built-in sounds, then the store sounds the scouted top
  games play, the ones our games kept, and the most favourited by
  developers (`catalog.py popular`). Only a game's signature sounds are its
  own. The user's keeps make the library, proposed to `sandblock-library`
  through the library agent.
- **One sound per game.** A sound direction (`docs/SOUND_DIRECTION.md` and
  its numbers in `docs/sound/direction.json`) says which standard sounds the
  game takes and what is its own, the space, the loudness ladder and a
  never-list, written in the research task. `mix.py` holds the sound table to
  it: each variant levelled as one mix, silence trimmed, fades added, streaks
  in the key when the direction sets one, and the sound that does not sound
  like the rest of its group named.
- **A catalog of every licensed sound.** The Creator Store search filters by
  creator: every ProSoundEffects and APMOfficial sound (public, licensed to
  every experience) is crawled with its full name, category and duration
  into `build-tests/reference/sound-catalog/`, beside a seed of the 1,639
  verdicts the earlier games recorded on 1,117 ids (198 of them the user's
  own words). Searches rank down what other games already use and print
  the user's rejections.
- **The user's ear, in minutes.** `board.py` serves a local page that plays
  each candidate as the game would (layers, delays, volume, pitch, regions,
  fades), five times in a row or up a streak, beside its spectrogram; the
  user's keep, maybe and reject land in the game's
  `docs/sound/verdicts.jsonl`, which every later search reads. A T2+ sound
  and the UI kit are not done until the user has heard them.
- **What top games sound like.** The Roblox client caches what it loads
  (`rbx-storage.db`). `scout.py` reads a copy of it after a play session on
  the user's PC, files the session's audio under the game and its genre,
  names the licensed sounds in it and finds licensed lookalikes for the
  rest. Scouted audio is a reference: it stays in the machine's cache and is
  never committed, uploaded or shipped.
- **One runtime.** `SoundPlayer` plays the game's sound table
  (`src/shared/audio/sounds.json`, a ModuleScript through Rojo): variants,
  jitter, streaks in the scale, layers, debounce, ducking, fades, sliders
  that scale the authored SoundGroups.

The role (Conductor and Paperclip, boilerplate) now works this way, runs on
Opus like the other trades that judge their work by eye, and the Art
director reviews a sound task by what can be checked (the direction,
`mix.py`'s report, the user's verdicts) rather than by ear.

**Current:** written 2026-10-29. Measured on real sounds: the cards, the
pictures, the tags and the CLAP rankings (a punch description ranks Body
Impact 3 first; its nearest sound is its sibling Body Impact 2), and
`mix.py` on a sample table (it trimmed Body Impact 3's 0.19 s of silence,
tuned two bell dings 40 cents into the key and flagged a boom that loses
27 dB on a phone). Three "designed" UI kits were heard and rejected (see
above); the tool that made them was removed. ProSoundEffects and APMOfficial audio downloads without
authentication; other users' uploads need an Open Cloud key with the Legacy
Asset API permission (the current key answers 403). Not yet run: the
`SoundPlayer` in Play mode, the board in a browser with the user, and a
scouting session on a top game. **Later:** the standard library proposed to
`sandblock-library` once the user has kept its sounds on the board; the
scouting playtest tool driving the sessions.


## SB-041 — Agents run the Creator Hub's actions on their own game

**Status:** Accepted — amends [SB-017](#sb-017--creator-hub-analytics-is-a-separate-process-behind-the-same-gateway)

An agent team runs a game end to end, but everything past the code — a game
pass, a price, a badge, a language, a place, the servers after an update —
still needed someone on the Creator Hub. So a project's agents now get what
the Creator Hub lets the owner do to **that game**, and nothing outside it.
A human still decides what costs Robux, cannot be undone, or changes who can
play, from the agent's chat or from Discord.

- **Pinned from the Creator Hub's own code, then run.** The Creator Hub
  ships generated API clients; `sandblock-code/scripts/creator-hub-operations.mjs`
  reads them as text (2,094 operations, 1,047 writes on 2026-10-29). Each
  action was then sent with `scripts/creator-hub-request.mjs` against a
  private sandbox game, *Sandblock Creator Hub Sandbox* (universe
  10773656396, created through SB-034), and its effect read back. Only those
  go in the catalogue (`desktop/electron/creatorHubActionCatalog.ts`), each
  with its verification date; what Roblox refused, or what could not be read
  back, is listed as unavailable with the reason, and cannot be run.
- **The connected account's session, in the app.** Like the store page
  (SB-033), the actions run in the app's main process with the account the
  Creator Hub tools read through; the cookie never leaves it. Open Cloud is
  not used: most of these actions have no Open Cloud equivalent, and the
  Creator Hub itself calls these endpoints with the session.
- **The project's game only.** The universe comes from the project, never
  from the agent, and every id a call names — a place, a game pass, a
  developer product, a badge, a social link, a notification string — is
  checked to belong to it before anything is sent. Collaborators,
  permissions, group roles, API keys and payouts are not offered.
- **Three tools, many actions.** On a project endpoint whose per-project
  **Creator Hub actions** setting is on (this machine's, off by default):
  `creator_hub_actions` lists the catalogue with a JSON Schema per action,
  `creator_hub_action` runs one, and `creator_hub_action_status` waits for
  one still pending. A catalogue rather than a tool per action keeps the
  context cost of dozens of actions to three tools. Parameters are checked
  strictly: an unknown name is refused, never ignored. Images come from the
  game's repository, like the store page's.
- **Who decides.** `read` and `write` actions run at once. `approval`
  actions wait up to ten minutes for a human: making the game public,
  archiving it, removing a place, shutting every server down, restarting
  servers that are up to date, letting anyone copy a place, publishing an
  experience event, sending an update announcement to every follower. Paid
  badges are not offered yet; free ones (five a day) are a write. Some
  actions read before they are run or asked about: an announcement is
  refused at once when Roblox's text filter blocks it or the last one went
  out less than 3 days ago (the Creator Hub's own limit; Roblox answers 500
  otherwise), and the card for an event quotes its title and dates.
  - **In the chat**: the gateway asks the human at the agent's client with
    an MCP elicitation on the call itself, the same kind of question card as
    Claude Code's own. Declining refuses; dismissing leaves the question to
    Discord.
  - **On Discord**: the bot polls `GET /roblox/action-requests/pending`
    (runtime API 12, the approver key of SB-035) and posts a card in the
    game's channel, or `#studio` when the game has none; approving what
    cannot be undone takes two clicks.
  - The first answer wins; the other side finds the run no longer pending.
    With neither able to ask — no question support in the client, no bot
    connected — the action is refused at once rather than left waiting. The
    agent can never answer: the chat answer reaches the app over the
    gateway's process channel, which no agent can write to.
- **Recorded.** Every write and every approval, with who decided, goes to
  the Activity log; the approver's `recent` list keeps the last hundred runs
  that waited.

**Current:** implemented in `sandblock-code` on `feat/creator-hub-actions`
(catalogue, service, runtime API 12, gateway tools, the setting in a
project's Agent tools), tested against a fake Roblox and a fake app, and 54
actions verified on the sandbox: experience settings, privacy and
archiving; places (settings, create, remove, versions, rollback); servers
(restart, shutdown); game passes and developer products (list, create,
update, icon); badges (list, create, update, icon); languages, automatic
translation and translated name and description; social links;
notification strings; experience events (list, create, update, publish,
cancel, delete) and update announcements (history, send); data stores and
secrets (list). Making the sandbox public was refused by Roblox until its
maturity questionnaire is filled in, which is the expected refusal. The
Discord cards are in `sandblock-discord-bot` on
`feat/creator-hub-action-approvals`. Not yet run through the app and the
bot themselves: both need a merge, a rebuild and a restart.

**Later:** secrets (values must be sealed with the experience's key),
data store entries, bans and MessagingService (Open Cloud only: a key with
the universe's scopes), paid badges, subscriptions and pricing tools,
alerts, immersive ads, matchmaking and experiments — each pinned the same
way before it is offered.

**2026-11-27 — the Creator Hub's new pages, and a weekly watch.** Romain
noticed Creator Hub features the actions did not cover (« y'a des nouvelles
fonctionnalités mais notre mcp creatorhub actions ne les prend pas ») and
asked for them, then for an agent that adds new ones every week, which he
validates on Discord or in the QG.

- **Added** (`sandblock-code` `feat/creator-hub-new-actions`, pinned from the
  Creator Hub's code and network, run on the sandbox and read back the same
  day): pass free trials, promotional text, the Shop (list, move, new
  category), Managed Pricing (read), Quick Words, Configs read by
  ConfigService (publishing and restoring wait for a human), servers with
  their region, image translation per language, audience and early testers
  (read), rule violations (read), referral rewards (read), and **bans**: the
  Creator Hub now reaches Open Cloud's user restrictions with the session
  (`apis.roblox.com/user/cloud/v2/...`), so banning no longer needs a key. A
  ban waits for a human; lifting one does not. What could not be run is
  listed as unavailable with the reason (adding early testers: no eligible
  test account; Managed Pricing changes: Roblox blocks them until
  2027-01-04; leaderboards and other Config-backed pages; appeals).
- **The weekly watch** (`~/sandblock/creator-hub-watch`, Monday 10:00): it
  re-reads the Creator Hub's operations, compares them with last week's, and
  reads the DevForum announcements. With nothing new for games it stops
  quietly. Otherwise an agent (`claude -p`, Opus) pins and verifies the new
  operations on the sandbox only, adds them with tests on a branch of
  `sandblock-code`, and the branch comes to Romain as one card, in his DM
  and in the QG's « À toi », with **Approuver** (the branch is pushed to
  `main`, rebased and re-tested first if `main` moved) and **Refuser**. One
  proposal at a time. The bot and the QG only relay the click to the tool's
  CLI, as for the library's cards.


## SB-042 — The Conductor runs every game; Paperclip is dropped

**Status:** Accepted (2026-11-02) — supersedes in part
[SB-032](#sb-032--a-games-agent-team-is-a-paperclip-company-the-game-carries)
and [SB-036](#sb-036--a-new-game-comes-with-its-agent-team-and-its-discord-channel)

Since SB-032 a game's agent team was a Paperclip company. The Sandblock
Conductor (`sandblock-conductor/`, web UI on `:3200`) was then built to
schedule the same kind of team, and Romain, who runs the studio, decided on
2026-11-02: « retire complètement l'équipe paperclip, maintenant c'est
beaucoup mieux notre propre orchestrateur ». From now on **every game's agent
team is run by the Conductor, and no new game gets a Paperclip company.**

Why:

- **The Conductor already gives what Paperclip gave, and more of what the
  studio needs.** Its own triage (the project manager looks at a stuck task
  before the board), its Discord bridge, and its Machines page (one Conductor
  per PC, an admin one watching the others) replace Paperclip's task tree,
  Project manager wake-ups and its watchdog for lost hand-offs.
- **Agents kept going around the creation path.** To avoid setting up the
  Paperclip team, agents made games by hand instead of with
  `sandblock-code new`: Totally Normal Obby and Punch to Escape were built
  that way and got no GitLab project. With no heavy team step in `new`, the
  one path is also the easy one.
- **One orchestrator to maintain**, instead of two that agents had to choose
  between.

What changed:

- **`sandblock-code new` and the app's New game form** no longer set up a
  Paperclip company. After the repository (from the boilerplate), its GitLab
  project and the places, they add the game to the Conductor
  (`POST /api/games {repo, name}` on `127.0.0.1:3200`, the address set by
  `SANDBLOCK_CONDUCTOR_URL`) and import its `conductor/tasks.yaml`. The game
  starts **paused** until the board presses « Lancer ». A Conductor that is
  down is a retryable step (`conductorError`), not a failed creation: the
  repository, the GitLab project and the places are kept, as SB-036 already
  required of any failed step, and it is retried with `sandblock-code
  conductor`, `POST /projects/conductor` (runtime API 13) or Settings › Agent
  team. The `sandblock-code team` command, `POST /projects/team` and the
  app's Paperclip team step are gone; an old `paperclip` entry in
  `.sandblock-code.json` is ignored and dropped on the next write.
- **Playtest reviews** (SB-038) are no longer sent as a Paperclip issue: the
  Conductor has no route to create a task from outside yet, so an analyzed
  review is copied for the team as Markdown (« Copy N for the team »), and
  the board pastes it where it belongs. A Conductor route would plug in there.
- **No Discord channel opens by itself for a new game**: the bot's
  `autoChannels` only followed new Paperclip companies. Open until the bot
  follows the Conductor's games.
- **The game boilerplate** no longer ships `paperclip/` nor
  `scripts/paperclip-team.sh`. Its team is `conductor/` only: `team.yaml`,
  `rules.md`, `roles/` and `tasks.yaml`, with a project manager that triages
  stuck tasks.
- **The shared skills** (`roblox-agent-team`, `to-tasks`, `design-challenge`
  and the per-role ones) describe the Conductor team: tasks in
  `conductor/tasks.yaml`, questions to the board through the task's
  `question` answer, worktrees owned by the Conductor.

**Current:** implemented in `sandblock-code`, `sandblock-game-boilerplate` and
`sandblock-skills`; the root docs describe the Conductor as the team
orchestrator.

**Open, not changed yet.** These keep running for the companies already on
them until the board retires them:

- the machine's Paperclip instance and its systemd service;
- the `sandblock-paperclip/` child repository (its config and watchdog), now
  the legacy instance;
- the companies still in it: Throw a Weapon, Heaven To Hell Obby, and
  Sandblock Labs with its Library Curator routine (the daily library pass,
  [SB-030](#sb-030--one-library-agent-proposes-reusable-content-a-human-merges-it));
- the Discord bot's Paperclip bridge, which still serves those companies'
  channels. The channel of a game on the Conductor is the bot's Conductor
  side.

Moving those companies to the Conductor, moving the Library Curator, and
removing Paperclip and `sandblock-paperclip/` are each a later decision.

## SB-043 — An installed Sandblock Code updates from GitLab releases and ships no sources

**Status:** Accepted (2026-11-04) — replaces, for machines that do not develop
the app, the source update planned in
[`MACHINE_SETUP_AND_UPDATES.md`](MACHINE_SETUP_AND_UPDATES.md#3-in-app-updates)

A computer that only uses Sandblock Code (an employee's, a client's) must not
need the workspace checkout to run it or to update it, and must not receive
the sources. Romain asked on 2026-11-04 for « une version de sandblock code qui
va chercher les update […] sans source code direct pour mettre sur le pc d'un
employé », its releases « dans le gitlab », and « la config avec toutes les key
[…] pas compilée dedans mais juste pouvoir les config dans l'app ».

So **such a machine runs a Windows installer built by `npm run release` in
`sandblock-code`, and updates itself from the releases of the private GitLab
project `roblox/sandblock-code-releases`.**

- **What ships is built code only.** The gateway bundle, the Electron and
  Creator Hub outputs (minified, no tests or source maps), the renderer bundle,
  `prompts/` and public npm packages, in `app.asar`. Beside it in `resources/`,
  because other programs read them: the agent plugins with the shared skills at
  their committed HEAD, a Linux Rojo for WSL (the fork build when there is one,
  else the release `aftman.toml` pins, with its MPL licence), and the Studio
  plugin, which the app installs at start. `@sandblock/ui` and the renderer's
  libraries are dev dependencies, so their sources stay out. Minified code can
  still be read with effort; the protection beyond that is contractual.
- **No key is compiled in.** Settings › This machine (also in the launcher)
  holds every setting a checkout kept in `.env`: the GitLab URL and tokens, the
  Conductor URL, the Gemini and remove.bg keys. Secrets go to the keychain
  vault, the rest to `userData/app-config.json`; a `.env`-style file can be
  imported in one go, which is how a machine is handed its config with the
  installer. A real environment variable still wins, then the setting, then a
  checkout's `.env`.
- **Updates are read with the user's own token.** A personal access token with
  `read_api`, entered once in Settings. The app checks at launch and every 30
  minutes, downloads by itself, and installs when it quits or on « Restart and
  update », which first stops the Rojo servers, agents and place copies as
  quitting does. Taking someone off the releases project stops their updates.
  The installers are generic package files, whose links go through the API that
  accepts the token.
- **Publishing needs a separate token**, `api` scope on the releases project,
  in `SANDBLOCK_RELEASE_TOKEN` on the machine that publishes. A release matches
  a tag (`npm version`), and the script refuses local changes in the app; the
  Studio plugin and the shared skills ship at their committed HEAD. The script
  creates the GitLab release before uploading: electron-builder's parallel
  uploads each tried to create it, and the first release (0.2.0) lost its
  `latest.yml` that way until it was added by hand.
- **It is built from WSL.** Linux packages the app; Windows' own Node turns it
  into the NSIS installer, which off Windows needs Wine.

**Current:** implemented in `sandblock-code` (`appConfig.ts`, `appUpdates.ts`,
`appBundle.ts`, `studioPluginInstall.ts`, `scripts/release.mjs`); 0.2.0 is
published (2026-11-04), not yet installed on a machine.

**Not covered:** WSL with Ubuntu, Claude Code, git with an SSH key for
`git.shulkr.net` and Aftman are still prerequisites of the machine; the
`sandblock-code` WSL command is not installed with the app; the installer is
not code-signed, so Windows SmartScreen warns on first install. Developer
machines keep `npm run update`.


## SB-045 — An agent names the place version to publish; a human puts it live

**Status:** Accepted (2026-11-05) — amends
[SB-041](#sb-041--agents-run-the-creator-hubs-actions-on-their-own-game).
SB-044 is the Discord DM assistant, which is not recorded here yet.

Getting an update to players was the last step that needed someone at Studio:
find the version, check it holds the work, publish. Agents now do all of it
except the publication itself, which stays a human's decision.

- **The version is one Studio saved, not a Rojo build.** The world of a
  Sandblock game lives in the place (rooms, maps and UI are built in Studio,
  see `roblox-game-conventions`), and the repository's Rojo tree leaves
  `Workspace` empty. A place built by `rojo build` and uploaded to Roblox would
  have no map, so none is uploaded. Once Rojo has synced the code into the
  place, Studio saves it to Roblox (File › Save to Roblox). That saved version
  holds the world and the code together, and it is the one that goes live.
- **A check proves the version holds the code.** `check_place_version
  {place?, version?}` takes the newest saved version of a declared place (the
  main place unless a key or PlaceId is given). The place must be declared and
  published, and Roblox must place it in the project's universe. Sandblock
  Code then builds the repository's release tree with the pinned Rojo
  (`RojoManager.build`, through WSL like `serve`) and downloads the version
  with the connected account. A Lune script looks for every script of the
  build at the same path in the version, with the same class and source.
  Scripts the version has beyond the build are not compared: they are the
  place's own scripts and the test tree Studio syncs. The two files are
  deleted afterwards. The version is ready when every script matches and it is
  newer than the published one.
- **Before and after are traced.** The answer gives the published version (as
  the version listing marks it), the previous check of the same place (its
  version, commit and whether it was ready, kept by the app per place), and
  the repository's HEAD commit the build was made from. That shows which
  commit a version carries, and that a new save really holds the change.
- **Which tree is the release.** First the place's own `places[].rojoProject`
  (a lobby and a game). Then `default.project.json`, Rojo's default and the
  boilerplate's production tree. Then the project's `rojoProject`. The project's
  `rojoProject` is what Studio syncs while the team works, and in most games it
  is `tests.project.json`: the same tree plus the test specs and
  `scripts/studio`. A file named like a test tree is refused rather than built.
- **Publishing is `place.rollback` with `published: true`, approved by a
  human.** The check returns that Creator Hub action call ready to send. Its
  risk is now `approval` when `published` is true (reason `players`): it
  waits for the answer in the agent's chat or on Discord, as SB-041's other
  approvals do. Without `published` it only makes a version the latest in the
  history, and stays a `write`.
- **Off by default, per project.** The **Place release** setting (Settings ›
  Agent tools, this machine's) gates the tool at the gateway and the route in
  the runtime service, `POST /runtimes/{id}/place-release/check` (runtime API
  14), like the store page's (SB-033).
- **Not an Open Cloud upload.** Open Cloud's place publishing API
  (`POST /universes/v1/{universeId}/places/{placeId}/versions?versionType=Saved`,
  with a key that has `universe-places:write`) was the first plan. It is not
  used, because it uploads a file, and the only file the repository can build
  has no world. It becomes useful once a game's whole world is in its
  repository.

**Current:** implemented in `sandblock-code` on `feat/place-publish`
(`desktop/electron/placeRelease.ts`, `RojoManager.build`, the
`check_place_version` tool, the setting, the `place.rollback` risk). It is
tested with a fake Roblox, and the Rojo build and Lune comparison are tested
for real on a small tree. Nothing was published or uploaded to Roblox. The
saved-version listing is the one SB-041 verified. The download
(`assetdelivery` with a version) and the listing's published flag
(`isPublished`, read leniently) are not yet checked against a real game.

**Not covered:** an agent cannot make Studio save to Roblox. A human or Team
Create's autosave does, and the check says when no saved version holds the
code yet. The installed app does not ship Lune: it uses the one Aftman
installed in WSL (`lune-org/lune`), or `SANDBLOCK_LUNE_BIN`. Non-script
content is not compared.

## SB-046 — Agents playtest from scenarios replayed in one call, and audit through one call

**Status:** Accepted (2026-11-11).

Agents playtested by calling StudioMCP's tools one at a time. Every action
cost a model turn, and every console dump and image went through their
context, so they tested rarely and late. Map and UI checks were scripts inside
skills, which the agent read and pasted into `execute_luau`, or ad-hoc Luau it
wrote itself.

- **A game keeps its playtests as files.** They are JSON files in
  `tests/playtests/`. Each step is one object with one action: `wait`,
  `waitUntil`, `press`, `type`, `click`, `walkTo`, `luau`, `assert`,
  `capture`, `noErrors`. Luau travels as strings. JSON rather than typed Luau,
  because the runner sends each snippet to Studio as text, so the typing would
  be lost. Rather than YAML, because implicit types bite there (`press: Y`
  reads as a boolean). The CLI's `check` subcommand validates a folder without
  Studio, so a game's `check.sh` can run it.
- **One call replays a scenario, with no model between the steps.** The entry
  points are `sandblock-playtest run` (a CLI, an MCP client of the project's
  endpoint) and the `run_playtest` gateway tool, both over one core in
  `sandblock-code` (`src/playtest/`). The answer is PASS, FAIL, INCONCLUSIVE
  or REFUSED, one line per step, the first failure with its console lines,
  and only the paths of the captures. A click goes through
  `user_mouse_input` on the GuiObject's path, as a player's click does, after
  checking the object is shown and on top.
- **A PASS needs proof.** Studio's scripts, hashed in Edit mode, must equal
  the build's: the checkout on disk for the CLI, the place's Rojo session for
  the tool. Every step must pass and the console must have been read. Without
  the proof the verdict is INCONCLUSIVE, which wins over FAIL.
- **The target is one named place:** a declared place, a place copy or a
  worktree copy. A Studio already playing, an answer from another Studio, or
  several Studios on one place are refused, not guessed.
- **Cleanup is the runner's job.** Play always stops and the Edit camera is put
  back. Nothing else is written in Edit mode, because a Team Create place
  would autosave it.
- **Starting data, on a copy only.** Romain asked for it on 2026-11-11: « rajouter un
  initial database […] pour que l'agent puisse setup des cas très spécifiques […]
  pour chaque test ».
  - **The fields:** a scenario may give `save`, a partial player save whose
    top-level keys replace the reconciled save's, for every player who joins.
    It may also give `stores`, raw GetDataStore entries for the game's other
    systems; OrderedDataStore is later.
  - **Refused on a declared place:** it has the real DataStores, and Team
    Create would autosave the write.
  - **Transport:** no StudioMCP tool passes test arguments to Play, so the
    runner sets `ServerStorage.SandblockPlaytestSeed` (JSON, version 1, 32 KB
    at most) in the copy's Edit DataModel right before Play. It removes it in
    every cleanup. That is its one Edit write, on copies only.
  - **Game side:** the game applies the seed only when its saves are in memory
    (a Studio session whose PlaceId is 0), before anything reads the save. It
    checks the shapes and numbers, then answers `SaveSeed` = `"applied"` or
    `"rejected: <reason>"` on each player, with the defaults loaded on a
    rejection. Anything but `"applied"` makes the run INCONCLUSIVE.
  - **Seeded passes:** a seeded pass is not re-checked with Roblox for the
    session.
  - **One accessor for DataStores:** all game code goes through the
    boilerplate's `classes/data-stores`, which serves the in-memory store on a
    copy and Roblox's elsewhere. `check.sh` refuses any other
    `DataStoreService` call, so `stores` reach every system. A `stores` entry
    naming a Lapis collection is refused.
- **Audits use the same delivery.** A map audit (z-fighting, floating parts,
  unanchored parts) and a UI audit per viewport (off-screen, text that does
  not fit, overlapping buttons, small touch targets) are one Luau core behind
  a CLI (`sandblock-audit`) and gateway tools (`audit_map`, `audit_ui`). They
  are not skills.
- **Why a tool or a CLI and not a skill:** the bench of 2026-11-10
  (`~/sandblock/audit-bench`, 88 Sonnet runs, $17.46) found a tool and a CLI
  equally accurate and cheap. A skill was as accurate but cost about twice as
  much and took nearly three times as long, because the agent pastes the
  script into `execute_luau`. Ad-hoc Luau reached a precision of 0.76 to 0.83
  against 1.00.
- **A game's CLAUDE.md names when to run them.** In a dev task that did not
  mention audits, agents used the capability unprompted in 4 runs out of 10
  without that line, and in 15 out of 15 with it. Recall was 0.89 for runs
  that audited, against 0.25 for runs that did not. That line is what gets
  either capability used.
- **A new menu or mechanic comes with its scenario.** A reviewer sends new
  work back without one. A fix task adds none and replays only the scenario
  that covers it (the Conductor's rule 11).
- **Before every publication, the whole suite passes on main.** Romain's
  call (2026-11-11): « on rajoute les playtests qui sont run […] avant une mise
  à jour importante […] pour voir si rien n'a été cassé », then before every
  publication rather than only large ones, and blocking. A FAIL or an
  INCONCLUSIVE blocks the publication until it is fixed, unless the board
  answers that it ships anyway. The Lead dev runs it (`lead-dev.md`), as does
  any session that publishes (`CLAUDE.md`).
  - **Where:** on a copy of the version to publish (`get_place_version`, then
    `open_place_copy`), never on the real place, so seeded scenarios run and
    no test touches the real saves. A plain copy syncs the copied place's Rojo
    session, which serves the main checkout.
  - **How:** with `scripts/playtest.sh --release --one-session --place <copy
    key>`, which is INCONCLUSIVE unless it plays the main checkout on `main`
    with nothing uncommitted.
- **A suite plays in one session.** Romain, 2026-11-11: « y'a moyen de faire un
  long test plutot que plein de petit test qui lance 15 fois le studio ».
  `--one-session` (`oneSession` with `files` on `run_playtest`) proves the
  build once and starts one Play per distinct starting data instead of one per
  scenario, each scenario with its own verdict. A scenario of a session closes
  what it opened; a ScreenGui it leaves enabled is a warning, never a failure.
  Scenarios may run up to 500 steps and 3600 s.
- **Later:** two players, devices, performance samples, video bursts (a clip
  for the human, a contact sheet for the agent), camera moves. The scenario
  format reserves them and refuses them clearly for now.

**Current:** merged and pushed on 2026-11-11 (`sandblock-code` 0b735a5,
boilerplate 94ca485); every change went through fresh-agent reviews whose
findings are fixed. `sandblock-playtest` and `sandblock-audit` are on PATH
(`~/.local/bin`), and the app is rebuilt; the gateway tools appear once it is
restarted.
- **`sandblock-code`:** the runner with seeds, plus the audits. It has unit
  tests, a fake Studio, a Lune compile of every generated script, and every
  call checked against StudioMCP's published schemas. The audits give the
  bench's results line for line on random maps and GUIs, with a before/after
  check that they change nothing.
  - **In Studio:** a scenario passed on First Person Shooter's main place on
    2026-11-11 (a lobby with no character, a full-screen GUI), after two fixes
    that run found. The map audit read FPS's 8 maps under
    `ServerStorage.Maps` (5,050 parts, clean), and the UI audit its 20 screens
    under `ReplicatedStorage.Screens`. Nothing has run on a place copy yet, nor
    a seeded scenario (FPS predates the boilerplate's seed support).
  - **The UI audit on phones:** it does not apply a UI kit's run-time
    layout (`TextPx`, phone slots), so phone results on such a game are mostly
    not what a player sees; the output counts those elements.
  - **Canonical docs:** `sandblock-code/docs/playtest-runner.md` and
    `docs/studio-audits.md`.
- **The boilerplate:**
  - `tests/playtests/` with a boot scenario and a seeded one.
  - The `check.sh` hooks, `scripts/playtest.sh` and `scripts/audit.sh`
    (exit 5 when their CLI is missing).
  - The CLAUDE.md section, and the Conductor rules and roles above.
  - `SaveLoaded`, the in-memory saves, the DataStores accessor and the seed.
- **Already created games** keep their own `CLAUDE.md` and `conductor/`, so
  none of this reaches them until it is carried over.

**`--one-session`:** merged on 2026-11-13 (`sandblock-code` c66b77b,
boilerplate 7080311); the CLI is rebuilt, and `run_playtest`'s `files` and
`oneSession` appear once the app is restarted. On a copy of Run a Dino Shop!
the same day, 6 scenarios ran in 2 Plays in 1 min 30 s, against about
4 min 27 s one Play each (a Play there starts in about 22 s and stops in about
7.5 s). Every step passed, but no PASS: the borrowed copy's Studio was 34
scripts behind `main`. Games made before the boilerplate change keep their own
`CLAUDE.md` and `lead-dev.md`, so their pre-publication suite still runs one
Play per scenario until they are carried over.

**Not covered:** games made before the boilerplate's in-memory store still
need their save on a copy (PlaceId 0 has no DataStores). Clicks in the device
simulator, ScreenGuis with `IgnoreGuiInset` and gamepad input are unverified.
Nothing in the app enforces the suite before a publication yet: the rule is
the team's, and the publish approval does not check for a recent PASS. This is Studio only:
playing the real Roblox client is `packages/playtest-mcp`, a separate piece of
work.

## SB-047 — The Conductor holds a Studio outage, the PM decides what can change later, reviews look from the player's camera

**Status:** Accepted (2026-11-20). Review and numbers: [`conductor-review-2026-11-20/`](conductor-review-2026-11-20/README.md).

Romain (2026-11-20): games out of the Conductor were « clairement moins bien que
au début », « plus que super lent », and it asked questions the PM could answer
and stopped « pour rien ». Measured on Run a Dino Shop!: board-fix batches of 28
to 48 hours (4.9 hours for a bigger batch on Totally Normal Obby), playtest
replays taking 22 to 32 % of every step, 57 tasks relaunched by hand, 156 board
items after the build, 31 of them broken by an earlier fix, and an Art director
on Sonnet approving 118 of 131 visual reviews.

- **The Conductor** (`sandblock-conductor` 9a89008, 6d21160, 52c288a): a retry
  after requested changes goes back to the worker; a Claude API error or a
  Studio outage (the app not answering, its worktrees failing, its copies off)
  is not the task's: the Studio work waits under one banner and starts again
  by itself. The project manager answers a question on a game detail the board
  can change later with the recommended option (« Décision du PM »), and
  escalates only the board's calls. `no-review` sends a board fix straight to
  the Lead dev's integration. A prompt shows at most 24 notes.
- **The boilerplate's team** (d6eb197, adf1b02): the Art director on Opus;
  reviews only on the reviewer's own captures from the player's camera;
  scenarios replayed once by the worker and once by the Lead dev, never by the
  reviewer, 20 minutes at most on one; a fix batch is one task per screen or
  system with the board's words, chained when files overlap; every placeholder
  has its replacing task; the board's eye (twelve taste calls in Romain's
  words) leads the two visual reviewers. Dino Shop's run and copy settings
  came back into the template.

**Not done:** already created games keep their `conductor/` until it is
carried over (Run a Dino Shop!'s checkout was busy with hand work). The shared
skills were not edited: the taste digests list about 170 missing calls for
Romain to accept. Rollback: the tag `before-2026-11-20-quality-pass` in both
repositories.

## SB-049 — A Live ops Planner plans the two weeks after a game's launch, switched on per game

**Status:** Accepted (2026-11-26).

Romain (2026-11-26): « pour chaque jeu du conductor, j'aimerais qu'il y ait un agent
qui planifie pour les 2 prochaines semaines après le lancement du jeu les choses à
faire, c'est-à-dire tester les miniatures, check les analytics, check les bugs et les
fixe lui-même », then « c'est plutôt juste Live ops Planner (et on active ou pas cet
agent) ».

- **The launch.** The Conductor reads each game's universe on Open Cloud every 10
  minutes (the game's `GROUP_API_KEY`, else the group key in
  `~/.sandblock-conductor/env`). A game seen private, then public, launched then.
- **The switch.** Each game's page has a « Live ops Planner » switch, off until the
  board turns it on. On, the follow-up starts at the launch, or that day for a game
  already public; off, its days still to come wait.
- **The plan.** The team's `launch` role, `live-ops-planner` in the boilerplate
  (Sonnet, Opus for the plan and the reviews), gets `LANCEMENT-plan` in the part
  `Lancement` and writes the 14 days as tasks dated with `notBefore`: a first check
  three hours after the launch, a daily check, bug sweeps on J+2 and J+10, the
  thumbnails on J+2, reviews of the numbers on J+3, J+7 and J+14 (the last one asks
  the board to continue, maintain or stop). Each day is told what the days before it
  found.
- **It reads, the team fixes, the board publishes.** A bug becomes a fix task for its
  trade, with its usual review and integration, then a Lead dev publication task
  that runs the playtest suite and asks the board (SB-045). Prices, spending, the
  Home thumbnail set (the home-recs agent's) and the GDD stay the board's.
- What it reads and how: the shared skill `roblox-launch-followup`.

Tested on a copy of Stop The Volcano with its real Creator Hub data: the plan wrote
18 dated days and found a live bug (the 64 AnimationTrack limit, about 2 800 times
on 2026-11-24) with its fix and publication tasks; the first daily check read the
day right. Live in `sandblock-conductor` a301f0b, the boilerplate 081a87a and
`sandblock-skills` f2540a7; carried into the six Conductor games, every switch off.

## SB-050 — Every number about our games is kept in one database, with a journal of everything that changed

**Status:** Accepted (2026-11-27), phase 1 built.

Romain (2026-11-27): « une grosse database de toutes les datas des jeux et les data
externes potentielles afin d'avoir un dataset d'exception », to choose what to make,
improve live games, feed the agents and measure production, and « voir vraiment tous les
effets des MAJ sur les stats, les effets des events, des petits changements ». Our games
are tracked « même s'il n'y a pas de joueurs ».

- **Where.** `~/sandblock/sandblock-data`, its own repository: a DuckDB file on the main
  PC, read with SQL. Summaries go to the dashboard (Supabase) later, raw data stays local.
- **Our games (phase 1).** Each morning, about sixty Creator Hub metrics per game with
  their breakdowns, exact values, re-reading the days Roblox still revises; written
  reviews; each hour, the public page (players, visits, favourites, votes, title, icon,
  thumbnails, game passes and prices). `--backfill` reads as far back as Roblox keeps
  each metric (four years for most, thirty days for thumbnails, which is why they are
  saved daily).
- **The journal.** Every dated change in one table: publishes (Open Cloud versions),
  merges and commits, finished Conductor tasks, public page changes, Home thumbnails
  going live, and hand notes for what git never sees (events, ads, a YouTuber's video).
  `sandblock-data effect` compares the days after a change with the days before and
  says whether the gap is outside the game's usual noise, listing the other changes of
  the same window.
- **How the Creator Hub is read.** Through Sandblock Code's analytics server, never by
  new Roblox calls: its `creator_query_metric`, `creator_list_values` and
  `creator_player_feedback` take `format: json` (branch `feat/creator-json`), since the
  markdown answer rounds values and shows 31 buckets. The daily run starts that server
  on its own, over stdio, with the stats account's cookie read in memory from the
  workspace `.env` (as playtest-mcp does): no game window to open, works with the app
  closed. `--app` goes through each game's MCP in the app instead (SB-017's path).
- **Production.** Conductor runs (task, feature, role, model, time, tokens) are copied
  daily, to price features from what they really cost.
- **Later.** Phase 2: the whole Roblox market hourly from the public APIs (every
  experience above about 50 players, page changes, badge counts as a funnel proxy),
  RoTrends only to backfill history. Phase 3: a read-only MCP for the agents and the
  dashboard pages.

Roblox rules the catalogue did not say, found on the first run: `CurrencyType` is a
filter only for economy metrics, funnels break down by `FunnelStep` only, `PlaceVersion`
needs `Place`, `ThumbnailAsset` has no value list.
