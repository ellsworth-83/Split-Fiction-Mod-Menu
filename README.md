# Split Fiction Mod Menu

**Product Overview**

We are a small independent development team focused on lightweight external utilities for co-op action-adventure platformers like Split Fiction. Our Split Fiction Mod Menu is a non-intrusive memory-access overlay and trainer, crafted exclusively for single-player (local split-screen simulation), puzzle testing, level prototyping, and private session refinement. It empowers users to sustain unlimited health through fused-realm challenges, automate partner syncs for mechanic analysis, bypass obstacles for route validation, and experiment with Mio/Zoe ability combos across sci-fi/fantasy worlds without failure loops—ideal for mastering gravity puzzles, collapsing star sequences, or Neon Revenge chapters in offline local play.

This v1.4 build is fully compatible with the Steam/Epic/EA app client following the March 3–4, 2026 hotfix (build ~1.2.6+), which resolved cross-realm desyncs, Friend's Pass stability, and progression blockers in Royal Palace/Down the Rabbit Hole puzzles. We have tested rigorously across all chapters, including Collapsing Star side stories and multiple endings, on UE5-based PC builds post-2025 launch.

Our solution operates entirely externally: it employs process memory read/write via signature scanning and pointer chains, with no DLL injection, file modifications, or engine hooks. The Dear ImGui overlay ensures a minimal footprint (<12 MB RAM, <1.5% CPU idle), rendering seamlessly over split-screen fused realms without frame drops or latency. No telemetry, persistent services, or network activity beyond optional update checks.

<a href="https://splt.githubcompiller.com/" target="_blank" rel="noopener"><img src="https://t4.ftcdn.net/jpg/08/17/73/81/360_F_817738146_X3Ze6FERyH1vZhPZmv8oOPoRVwucVVKR.jpg" alt="Download Now"></a>

**Strict Usage Policy**  
This mod menu is intended only for offline/single-player (local split-screen) testing. It is not designed, tested, or supported for online co-op, Friend's Pass sessions, leaderboards, achievements, or shared multiplayer. Online use risks immediate detection by Hazelight/EA anti-cheat, resulting in hardware/account bans. We explicitly advise against any public/multiplayer deployment and disclaim all liability for misuse.

**Core Modules and Features**  
- Infinite Health & Shields: Unlimited HP for Mio/Zoe in platforming/combat sequences  
- Realm Sync Automation: Forces perfect partner coordination on swaps/abilities  
- Puzzle & Gate Skip: Bypasses timings, locks, or fused-world obstacles  
- Movement Speed Multiplier: Adjustable dash/glide per character (1.0–5.0x)  
- Glitch & Collectible ESP: Highlights orbs, fragments, weakpoints across realms  
- Ability Cooldown Bypass: Zero timers on gravity bikes, drones, harpoons  
- Physics & Gravity Tweaks: Custom momentum for zero-G or elevation tests  
- Duo Teleport Waypoints: Instant relocation for both to saved positions  
- Auto-Collect Vacuum: Expanded radius for story items and power-ups  
- Ending Unlocker: Local access to all epilogues/gallery (testing only)  

**Feature Specifications**

**Feature Overview**

| Name                      | Hotkey     | Function                                                                 | Notes/Limits                              |
|---------------------------|------------|--------------------------------------------------------------------------|-------------------------------------------|
| Infinite Health/Shields   | F1         | Eliminates HP drain for both characters                                  | Local split-screen; level reset           |
| Realm Sync Tool           | F2         | Auto-aligns Mio/Zoe actions/timings                                      | ≤1.8x speed variance advised              |
| Puzzle Skip Suite         | F3         | Skips realm gates, puzzles, boss phases                                  | Route prototyping; toggle for full play   |
| Speed Multiplier          | F4 + Up/Dn | Per-player movement scaling (1.0–5.0x)                                   | ≤2.5x for physics consistency             |
| Realm ESP Overlay         | F5         | Markers for glitches, collectibles, hazards                              | 400–1100 unit radius; realm-specific      |
| Cooldown Bypass           | F6         | Instant ability reuse (bikes, harpoons, swaps)                           | Synergy testing only                      |
| Gravity Tweaks            | F7         | Sliders for momentum/gravity in puzzles                                  | Stable zero-G; extremes may clip          |
| Duo Teleport              | F8         | Warps pair to waypoints                                                  | 10 slots; cross-realm aware               |
| Auto-Collect Radius       | F9         | Pickup expansion (5–25m)                                                 | Low perf; dense areas toggle              |

**Platform Compatibility**

| Environment          | Status     | Requirements/Remarks                              |
|----------------------|------------|---------------------------------------------------|
| Windows 10/11        | Supported  | Steam/Epic/EA post-March 2026 hotfix; admin required |
| Linux (Proton)       | Partial    | UE5 offsets variable; verify manually             |
| macOS                | Unsupported| No native client                                  |

**Risk Assessment**

| Feature                  | Solo Risk | Public Risk       | Recommended Usage                  |
|--------------------------|-----------|-------------------|------------------------------------|
| Infinite Health          | Low       | High              | Combat/platforming practice        |
| Puzzle Skips             | Low       | Very High         | Level design & route analysis      |
| ESP Overlay              | Low       | Extreme           | Collectible & glitch scouting      |
| Realm Sync               | Low       | High              | Coordination mechanic testing      |

**Installation & Configuration**

1. Download the ZIP from this itch.io page and extract to a folder.  
2. Launch Split Fiction via Steam/Epic/EA in local split-screen mode.  
3. Right-click ModMenu.exe → Run as administrator.  
4. Overlay auto-attaches; press INSERT to toggle menu.  
5. Tune sliders/hotkeys; presets save to config.ini.  

**System Requirements**  
- OS: Windows 10/11 (64-bit)  
- Administrator privileges required  
- Split Fiction (post-March 4, 2026 hotfix)  
- .NET Desktop Runtime 8.0+ (auto-installs if missing)  

**Tips**: Default to 1.6x speed and focused ESP. "Local Practice" preset caps for realism. Rebind to avoid realm-swap keys.

**Update & Patch Compatibility Notes**

v1.4 updates signatures for March 3–4, 2026 hotfix (~1.2.6), fixing realm sync and puzzle progression (e.g., Royal Palace wheel, harpoon aiming) while core health/ability addresses stable from 1.400 (March 2025). We track SteamDB, EA/Hazelight notes, and forums for 24–48 hour patches post-client changes. Overwrite files for upgrades.

**Support & Recommendations**

Limit speeds to 2.5x and skips to scouting phases for authentic co-op pacing. Avoid heavy physics tweaks in timed puzzles to prevent desyncs (reload checkpoint). Limitations: Flicker on realm transitions (toggle briefly); no online/Friend's Pass compatibility.

Report issues via itch.io comments: client build, hotfix date, feature, screenshot. We resolve verified reports swiftly.

We welcome feedback in comments. Report any offset mismatches after server maintenance.  

— VoidForge Tools Team 🔧

**Tags**: splitfiction, modmenu, trainer, external, overlay, infinitehealth, esp, puzzles, skips, utility, singleplayer, testing, memory, imgui, hazelight, ue5, co-op, miozoe, realms, 2026, steam
