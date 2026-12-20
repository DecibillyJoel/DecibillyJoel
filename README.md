### Hi, I'm Joe.

I build simple tools and tool mods, games, and game mods. I prefer to keep
my tools as unopinionated and utilitarian as possible. I believe in giving
power to the user and designing games and mods that let the player shape 
their experience and focus on fun gameplay choices and mastering mechanics.

---

#### Personal projects (games and websites)

| Repo | What it does |
| --- | --- |
| [portfolio](https://github.com/DecibillyJoel/portfolio) | My portfolio site. Astro, static, on Cloudflare Workers: [joeofsometrades.com](https://joeofsometrades.com) |
| [Smiles-Sadistic-Adventure](https://github.com/DecibillyJoel/Smiles-Sadistic-Adventure) | An endless semi-random bullet hell, created in Defold. |
| [WorkshopEngine](https://github.com/DecibillyJoel/WorkshopEngine) | A C++ game runtime for moddable, user-scripted networked games: a deterministic rollback core, the FlowScript rule language, bgfx rendering, and Jolt physics. |

#### Linux desktop tools

| Repo | What it does |
| --- | --- |
| [cachyos-tweaks-and-tools](https://github.com/DecibillyJoel/cachyos-tweaks-and-tools) | Small Linux tools for a CachyOS and KDE Plasma desktop: a runtime power lock, a gamescope launcher, camera preset fixes, and a mute key listener. |
| [camera-broker](https://github.com/DecibillyJoel/camera-broker) | Shares one AVerMedia C200 camera between several Linux applications at once. |

#### GitHub tooling

| Repo | What it does |
| --- | --- |
| [fork-ops](https://github.com/DecibillyJoel/fork-ops) | A reusable GitHub Actions workflow that merges the newest upstream release into a fork, raises the version to `<version>-fork.<n>`, runs the build and tests, and publishes a fork release with assets. |

#### 3D tools

| Repo | What it does |
| --- | --- |
| [blender_mcp](https://github.com/DecibillyJoel/blender_mcp) | Fork of the Blender Lab MCP server that adds asset libraries (Poly Haven, Sketchfab, Poly Pizza), scene export, and headless pipeline tasks for decimation, UV unwrap, rigging, LOD chains, and mesh editing. |

#### Lethal Company mods

| Repo | What it does |
| --- | --- |
| [LCUtils](https://github.com/DecibillyJoel/LCUtils) | Helpers for Lethal Company mods: config menu entries, item references that survive a save, spawnable scrap lists, and weighted random picks. |
| [ILUtils](https://github.com/DecibillyJoel/ILUtils) | BepInEx transpiler helpers for Lethal Company mods: a movable IL instruction cursor, stack-depth checks, and short constructors for `CodeInstruction` patterns. |
| [LC_GiftBox_Config](https://github.com/DecibillyJoel/LC_GiftBox_Config) | Configures the item inside a gift box. |
| [LCM-Template-TSPublishing](https://github.com/DecibillyJoel/LCM-Template-TSPublishing) | BepInEx plugin template with Thunderstore publishing built in. |

#### Everhood mods

| Repo | What it does |
| --- | --- |
| [Joeverhood](https://github.com/DecibillyJoel/Joeverhood) | An Everhood 2 mod that adds a weapon swap key, overworld sprint, and shorter God Machine bombs. |
| [EverhoodCB_BattleBrowser](https://github.com/DecibillyJoel/EverhoodCB_BattleBrowser) | Better file browsing for the Everhood Custom Battles client. A fork of `V8-Ninja/EverhoodCB_BattleBrowser` which fixes a severe performance issue affecting gameplay scenes. |

#### Desktop application tools / plugins

| Repo | What it does |
| --- | --- |
| [deadbeef-lyricbar](https://github.com/DecibillyJoel/deadbeef-lyricbar) | Synced, scrolling lyrics for the DeaDBeeF player. Fork of `AsVHEn/deadbeef-lyricbar` that fixes various crashes and stalls. |

#### Pi tools / extensions + tool / extension mods

Extras for [Pi](https://github.com/earendil-works/pi), the minimalist extensible coding agent harness.

| Repo | What it does |
| --- | --- |
| [pi-subagents](https://github.com/DecibillyJoel/pi-subagents) | Sub-agents and workflow orchestration for Pi: parallel execution, a live widget, a fleet view, and custom agent definitions. Fork of `tintinweb/pi-subagents` that prompts the user when the agent tries to explicitly select a subagent model and allows interrupting a running command inside a subagent. |
| [pi-paster](https://github.com/DecibillyJoel/pi-paster) | Turns pasted, dragged, or clipboard images into first-class Pi attachments. Fork of `beowulf11/pi-paster` that adds Linux clipboard image support, `file://` image URIs, a repair for queued submissions that lose an image part, and a paste keybind that also pastes text. |
| [superpowers](https://github.com/DecibillyJoel/superpowers) | Agentic skills framework and development methodology. Fork of `obra/superpowers` that corrects false harness and cost claims in the skills: an omitted subagent model inherits the calling session's model rather than the priciest tier, and any model name needs your approval before the agent dispatches it. |
| [pi-openrouter](https://github.com/DecibillyJoel/pi-openrouter) | OpenRouter provider wrapper for Pi: per-model routing suffixes, service tiers, provider pins, presets, the `/openrouter` menu, the `openrouter_request` tool, `/unstick` to rotate the sticky session key, and `/reroute` to pin the top eligible endpoint. |
| [pi-model-fixes](https://github.com/DecibillyJoel/pi-model-fixes) | Provider-agnostic Pi fixes for every model: a stop guard, an image guard, a tool guard with warn, prompt, and deny actions, and a reasoning-replay fix for `400 missing_tool_call_reasoning`. The `/model-fixes` menu sets each one. |
| [pi-context](https://github.com/DecibillyJoel/pi-context) | Agentic context management for Pi: checkpoint, timeline, and compact tools that keep a long session as a clean working set. Fork of `ttttmr/pi-context` that adds compaction hints, persistent skill injection, and a settings slash menu. |
| [pi-elevated-pkexec](https://github.com/DecibillyJoel/pi-elevated-pkexec) | Runs one bash script as root through `pkexec`, after an in-terminal approval window shows the reason and the syntax-highlighted script. You can accept, edit the script, ask for a change, or deny. It refuses to run in a session with no window. |
| [pi-ste](https://github.com/DecibillyJoel/pi-ste) | ASD-STE100 Simplified Technical English for Pi: the `asd-ste100` skill plus a `ste_lint` tool that checks nine rules and reports each violation with a line and column. |

#### Obsidian plugins / plugin mods

| Repo | What it does |
| --- | --- |
| [obsidian-onedrive](https://github.com/DecibillyJoel/obsidian-onedrive) | Syncs a vault with OneDrive, for consumer and work/school accounts. Fork of `JeffSteinbok/obsidian-onedrive` that gives additional power-user controls, such as syncing contents in the .obsidian hidden folder (including plugin binaries and data, including the plugin's own files). |
| [obsidian-openagent](https://github.com/DecibillyJoel/obsidian-openagent) | Pure-JS AI agent plugin with tool use, vault awareness, and mobile support. Fork of `nikitaclicks/obsidian-openagent` which adds mobile UI improvements, Gemini model selection, image generation, image editing, web-powered research, and OpenRouter sign-in with a pasted PKCE code. |

---

**Archived.** These repos are read-only and I no longer maintain them:
`pi-nanogpt` (NanoGPT provider for Pi, now that NanoGPT stops serving New York
on 1 January 2027), `pi-reasoning-replay-fix` (merged into `pi-model-fixes`),
Cider plugin set (audio device switching, QOL changes, a Mojave compatibility
patch, and a Windows updater), `discord.io` (improvements to a Discord bot library), 
`Mari0-Community-Edition` (migrated joystick input system from an older LOVE2D 
edition to a newer one), `SlipperyShotgun` (assisted another Lethal Company mod 
developer with their mod), and various other old outdated projects.
