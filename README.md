# HelixSR Decky

**0.1.54 download recovery.** An interrupted release download retries once from the beginning. The plugin verifies the archive size and SHA-256 before installation.

**0.1.53 DX11 upscaling:** God of War (2018) and the Windows DX11 version of Baldur’s Gate 3 can use HelixSR Scaler through Proton. Select Model E (2.0.0) or HLX FSR 4 Lite (3.4.1), then select DLSS in the game. The plugin configures the DX11 FFX bridge with frame generation off. In-game results on Deck are pending.

**0.1.52 Game detection and setup:** God of War (2018) exposed a 50,000-file scan limit. The scanner now handles up to one million files and 200,000 folders per game. For games with multiple executables, including Jedi: Survivor, Decky now remembers the executable and selected model when Steam reopens the panel. These cases have automated regression coverage. Steam Deck gameplay confirmation is pending.

**Read-only game files:** installing through the native FSR replacement failed with `Permission denied` when the game's FidelityFX DLL was read-only (file mode `0555`). **Recover interrupted file transaction** then failed the same way, so the game stayed blocked; its own files were not changed. Install and recovery now work with read-only files, and **Remove** puts the DLL back with its read-only permission. If 0.1.50 left a game blocked like this, update the plugin and choose **Recover interrupted file transaction**. Related cases are fixed too: repairing a missing file from a read-only copy, installing again after **Reset HelixSR setup** or importing an existing install when the saved original is read-only, and a read-only temporary file left behind by a crash. Reported and fixed by [SchwarzschildX](https://github.com/SchwarzschildX) ([#20](https://github.com/dawoodtogoo2020-code/HelixSR-Decky/issues/20), [#21](https://github.com/dawoodtogoo2020-code/HelixSR-Decky/pull/21)). Automated checks passed; the fix has not been checked with a real game on a Steam Deck yet.

**0.1.50 HelixSR 3.4.1 and HelixSR FG:** the HLX FSR 4 model now uses **HelixSR 3.4.1** (released upstream on 2026-11-17), with newer HLX FSR 4 and HLX FSR 4 Full builds and HelixSR Scaler 2.3.1. With Scaler, **Frame generation** adds **HelixSR FG (DLSS FG games)**, HelixSR's own frame generation in place of the game's DLSS Frame Generation: switch DLSS Frame Generation on in the game. **Frame multiplier** keeps the game's setting or sets 2× to 6×; Scaler's bundled NVIDIA Streamline 2.14.16 lets games whose own Streamline stops at 4× go higher. Games installed with HelixSR 3.3.0 keep their Scaler settings when you choose **Update**. Upstream tested frame generation on a BC-250 under Linux (FINAL FANTASY VII REBIRTH at 4×); neither 3.4.1 nor HelixSR FG has been checked on a Steam Deck yet.

**0.1.49 Dragon's Dogma 2 loader and switching to Scaler:** two requests from [Deck Wizard](#special-thanks). Dragon's Dogma 2 (Steam) now gets the **REFramework loader** section, like the other RE Engine games: **Add REFramework loader** adds only REFramework's `dinput8.dll` from the latest nightly, checked against GitHub's SHA-256 digest. OptiScaler's guide requires REFramework for this game under Scaler, and the Scaler note now points to the loader section. A native install can now move to Scaler with **Switch this game to Scaler**: one reviewed step restores the files saved before the native install and sets the Scaler route, keeping your model and release choice. Then choose **Install HelixSR for this game**. Before, you had to remove HelixSR, find the route button, and pick the model again. Automated checks passed; neither change has been checked on a Steam Deck yet.

**0.1.48 Red Dead Redemption 2 through Scaler:** [Deck Wizard](#special-thanks) found that Red Dead Redemption 2 works on the Steam Deck when OptiScaler loads as `winmm.dll` instead of `dxgi.dll`, with `WINEDLLOVERRIDES="winmm=n,b" SteamDeck=0 %command%` and DirectX 12 selected in the game. Until now that meant copying a `winmm.dll` in by hand after installing, because the plugin refuses a proxy file it did not add. For Red Dead Redemption 2, a new Scaler install now puts HelixSR's own reviewed OptiScaler in place as `winmm.dll`, and **Review Proton proxy launch option** adds `winmm=n,b` and `SteamDeck=0` for you, with Deck Wizard's warnings: select DirectX 12 in the game first, and only apply this override if you know what you are doing. Every other game still uses `dxgi.dll`. An existing Red Dead Redemption 2 install keeps `dxgi.dll`; to switch, remove it, delete any `winmm.dll` you copied in, and install again. See [Red Dead Redemption 2](INSTALL_GUIDE.md#red-dead-redemption-2). Automated checks passed, including an install from the real HelixSR 3.3.0 archive; the plugin's own `winmm.dll` install still needs an on-device check.

**0.1.47 Scaler reset after a game update:** a Scaler-route install could get stuck after a Steam game update. File changes, including Remove, stayed blocked, and **Reset HelixSR setup** was offered only for native installs. [Deck Wizard](#special-thanks) hit this with The Witcher 3 after it updated. Scaler installs now get **Reset HelixSR setup** after a game update too. Scaler only added files, so the reset removes just HelixSR's files and never touches the game's own files; a Scaler settings file changed after installation is saved in the reset archive first. Then install HelixSR again on the new build. A DX12 confirmation that lapsed because the update changed the executable no longer blocks the reset, and a file changed by another tool still does. Automated checks passed; the reset still needs an on-device check.

**0.1.46 REFramework without a launch option:** [Deck Wizard](#special-thanks) found that PRAGMATA works with HLX FSR 4 on the first try once REFramework's `dinput8.dll` is in the game folder, with no launch option: Proton loads it on its own. The REFramework loader section no longer says the `dinput8` launch option is required. It is now an optional **Add dinput8 launch option (only if needed)** step for a game that still crashes at startup. PRAGMATA is marked as checked on a Steam Deck, and its panel says how to confirm HLX is active: in Graphics, Upscaling shows AMD FSR3 and its description reads *Uses AMD FSR HLX FSR 4 (4.1.2)*. Automated checks passed.

**0.1.45 HelixSR 3.3.0 fixes:** HelixSR 3.3.0 installs again. Upstream re-published its ZIP on 2026-11-12 with rebuilt HLX FSR 4 and HLX FSR 4 Full DLLs (upstream notes: speed-test timing only, same picture), so 0.1.44's pinned digest no longer matched and every 3.3.0 install or update failed. That also explains reports that switching from Model E to HLX FSR 4 kept Model E, and that a game stayed "Not installed" after Remove. 0.1.45 pins the new build. The 3.2.0 prerelease is no longer offered, so HLX FSR 4 always uses 3.3.0; existing 3.2.0 games keep working and can update. A failed install or update now stays on the game's panel with its reason, instead of a short notification. Games that ship only AMD's combined FSR 3.1 DLL, such as God of War Ragnarök, explain that HLX FSR 4 goes through Scaler there and offer **Use Scaler for this game**. Thanks to [Deck Wizard](#special-thanks) for the reports. Automated checks, including install, update from Model E, removal and reinstall with the real 3.3.0 archive, passed; nothing has been checked on a Steam Deck yet.

**0.1.44 HelixSR 3.3.0:** choose **HelixSR 3.3.0 (HLX FSR 4 and HLX FSR 4 Full)** with the HLX FSR 4 model. It installs HLX FSR 4 natively or through Scaler 2.3.0, and with Scaler the Upscaler setting adds **HLX FSR 4 Full**, the full FSR 4.1.2 network (sharper, slower). Upstream lists the Steam Deck as supported for Full but has not tested it there. Existing 3.2.0 games can update and keep their Scaler settings. Model E stays on the reviewed 2.0.0 build: HelixSR 3.x's HLX DLSS and Preset K builds are not supported yet. See [HLX FSR on SteamOS](docs/hlx-fsr.md). Automated checks, including install, repair and removal with the real 3.3.0 archive, passed; nothing has been checked on a Steam Deck yet.

**0.1.44 RE Engine fix:** [Deck Wizard](#special-thanks) found that Resident Evil Requiem shows an unhandled exception at startup with HLX FSR 4 unless REFramework's loader is present. For Requiem, Monster Hunter Wilds, PRAGMATA and Onimusha: Way of the Sword, the plugin now offers **Add REFramework loader**: it downloads the latest REFramework nightly, checks GitHub's SHA-256 digest, adds only `dinput8.dll` without replacing an existing one, and can add the `dinput8` Proton launch override while keeping existing options such as a Lossless Scaling wrapper. Native-route installs now show why the upscaler overlay switch is unavailable, and the install notice says the panel can be closed while preparation runs. See [RE Engine games](INSTALL_GUIDE.md#re-engine-games-with-hlx-fsr-4). Automated checks passed; Requiem was fixed by hand on a Steam Deck, and this automated setup still needs an on-device check.

**0.1.43 upscaler overlay:** Scaler-route games (Model E and HLX FSR 4) get a **Show upscaler overlay in game** switch. It turns on Scaler's FPS overlay, which names the upscaler path it drives. Model E runs behind the FSR 3.1 interface, so the overlay may read FSR rather than HelixSR. See [showing the active upscaler](STATUS_GUIDE.md#show-the-active-upscaler-in-game). Automated checks passed; the overlay still needs an on-device check.

**0.1.42 one-time network build:** Model E's local network is built once per device for each HelixSR version and model. Other games on the same drive reuse it, and a game on another drive, such as a microSD card, gets a verified copy instead of a second build. Build tools are kept once per device, the job card shows live build progress, and a slow build is no longer stopped at 15 minutes while it is still producing output. HLX FSR 4 still needs no local build. Thanks to [Deck Wizard](#special-thanks) for the feedback. Automated checks passed; build time still needs an on-device retest.

**0.1.41 controls update:** Disable, Enable and Remove are visible directly below the selected game's install/update button. Action reviews explain restoration and use explicit confirmation buttons.

**0.1.40 recovery fixes:** adds a reviewed **Reset HelixSR setup** action for stale native installations and shorter warning cards with expandable details. See the [recovery steps](STATUS_GUIDE.md#resetting-a-native-installation-after-a-game-update). Automated checks passed; Cyberpunk recovery and gameplay still need an on-device retest.

**Latest:** Decky **0.1.54** includes **HLX FSR 4 (AMD FSR 4.1.2 Lite)** through the reviewed **HelixSR 3.4.1** release, with **HLX FSR 4 Full** and **HelixSR FG** as Scaler choices. Earlier HLX releases are no longer offered; games installed with them keep working and can update. Install [HelixSR-Decky-0.1.54.zip](https://github.com/dawoodtogoo2020-code/HelixSR-Decky/releases/download/v0.1.54/HelixSR-Decky-0.1.54.zip) from the [v0.1.54 release](https://github.com/dawoodtogoo2020-code/HelixSR-Decky/releases/tag/v0.1.54). Select the HLX model explicitly; Model E / HelixSR 2.0.0 remains the default. SteamOS gameplay, image quality, performance and frame generation with HLX remain unverified. See [installation, testing and rollback](docs/hlx-fsr.md). Desktop 0.1.21 changes are included in source; no 0.1.21 AppImage is published.

Decky **0.1.36** reuses the library list when opening dropdowns, selects **HelixSR 2.0.0** by default and offers a verified repair for missing managed files. **Refresh library and status** still rescans the library. Older releases are labeled explicitly, and package review is explained separately from game installation warnings. Frame-generation controls do not establish gameplay compatibility; see [settings and validation limits](UPGRADE_2.0.md).

An independent Decky Loader plugin for managing HelixSR on SteamOS. It does not include HelixSR binaries or NVIDIA-derived weights. It downloads a complete official release and builds the network locally under the upstream licenses.

Created by Blackheart909. HelixSR is developed separately by [Lone Wolf](https://github.com/lonewolf0622/HelixSR); this plugin is an independent integration.

[Support Blackheart909 on Ko-fi](https://ko-fi.com/blackheart909). Optional support helps with my work on this independent plugin and my other projects. HelixSR is developed separately by Lone Wolf.

[Download Decky 0.1.54 install ZIP](https://github.com/dawoodtogoo2020-code/HelixSR-Decky/releases/download/v0.1.54/HelixSR-Decky-0.1.54.zip) · [All releases](https://github.com/dawoodtogoo2020-code/HelixSR-Decky/releases) · [Step-by-step installation guide](INSTALL_GUIDE.md) · [Video setup guide by Deck Wizard](https://www.youtube.com/watch?v=lI_TUm_fPKU) · [Desktop AppImage and guide](DESKTOP_GUIDE.md) · [OptiScaler setup](OPTISCALER_GUIDE.md) · [Report a problem](https://github.com/dawoodtogoo2020-code/HelixSR-Decky/issues/new?template=bug_report.yml)

Use the **install ZIP** in Decky. Developer source archives, including older `-source.zip` files and GitHub's **Source code** downloads, cannot run as a plugin. If Decky reports **Failed to fetch dynamically imported module**, follow the [repair steps](INSTALL_GUIDE.md#failed-to-fetch-dynamically-imported-module).

## Features

* Optional [native menu labels](docs/menu-labels.md) rename The Witcher 3's direct-route FSR option to **Helix SR**. Off by default, with reviewed changes and exact original restoration. This is cosmetic; visible in-game verification is pending. Other games need separate verified adapters.
* Clear installation reasons and next steps in both interfaces, plus an optional experimental status HUD. Running games remain inspectable while file changes are paused. Runtime output and overlay helper health are separate. See the [status and overlay guide](STATUS_GUIDE.md) for evidence levels and display limitations.

* The Decky plugin and desktop app share a **HelixSR model** selector and display the installed model separately from the release and input route. Choose **Model E (NVIDIA DLSS 310.7.0)** or **HLX FSR 4 (FSR 4.1.2 Lite)**. The Scaler AMD-native provider is independent. Unknown conversion recipes stop before building or changing a game; updating the app can add reviewed model support. See [model support and future variants](MODEL_VARIANTS.md).

* Checks this Decky plugin's own GitHub releases on startup and once a day, with a saved opt-out and manual check. Shows current/latest plugin versions separately from HelixSR. Downloads and verifies the update's SHA256, size, manifests, required modules and complete ZIP before opening Decky's confirmation. Plugin updates wait for game operations to finish; they do not update per-game HelixSR installations.
* Discovers installed Steam games across library drives, Steam shortcuts with executable paths, Heroic, Legendary and Lutris installation records. **Import Games From → Import Now** rescans a selected launcher and reports found games, new entries and installation candidates without duplicates. Native and Flatpak launcher locations are supported. Import other Windows game folders through the file picker. Native Linux games, emulators and unresolved launcher wrappers remain unsupported or require a folder import.
* Separates static compatibility candidates, managed file state and recent runtime evidence. HelixSR requires DirectX 12, x64 Windows game binaries through Proton and AMD RDNA 1 or newer. A DLL filename does not prove a game uses a supported renderer.
* Detects official HelixSR updates, verifies archive size and SHA256, and supports the reviewed 2.0.0 package. Unknown releases never silently replace working files.
* Prepares locally generated network files as a cancellable background job. Acceptance is tied to the selected release digest. Uses upstream portable dependencies and a separate compiler prefix; never changes SteamOS system packages or a game prefix.
* Supports install, update, disable, enable, remove, explicit adoption of a legacy native HelixSR installation and recovery of interrupted transactions. Keeps essential originals and installation records in a named companion folder beside the game on the same filesystem. Cleans completed staging and temporary transaction copies.
* Reports OptiScaler files, whether the selected Helix route involves OptiScaler, mapped-module evidence where available and bounded log excerpts. Reports native game frame-generation settings, OptiScaler configuration, matching MAKO/LSFG-VK profiles and running-process environment separately. A configured multiplier or installed plugin is not proof of active frame generation.
* Explains missing OptiScaler/DLSS input, proxy override conflicts, backend/provider mismatches and overlay shortcuts. Preserves owned configuration edits through updates and disable/enable; removal retains configuration installation records. Reviewed Steam launch changes have durable recovery intents and preserve existing supported environment assignments.
* Blocks detected anti-cheat, active games, incomplete Steam installs/download staging, wrong architecture, unmanaged injector conflicts and changed managed files. Conflicted installations show Needs review with their recorded state and route. Native discovery prefers DLLs beside the game or executable before nested SDK copies; existing managed targets stay recorded. Uses no root plugin flag.

## Install

1. Install [Decky Loader](https://github.com/SteamDeckHomebrew/decky-loader).
2. Open Decky Settings, Developer, and install the current `HelixSR-Decky` release ZIP from a file. The ZIP is built from this source tree and contains the plugin's code only. Users of v0.1.0 need this one manual upgrade to get the plugin updater. Users of v0.1.1 can use **Plugin updates**.
3. Open HelixSR Decky and choose a game from the **Game** dropdown. Choose **Install HelixSR for this game** or **Update this game's HelixSR** directly below it, review the change and accept local preparation terms. The plugin handles required downloads, local preparation and per-game installation in one background operation and notifies you when it completes.
4. Select AMD FSR for a direct native replacement; for the OptiScaler route select the appropriate DLSS/XeSS/FSR input. See the included [installation guide](INSTALL_GUIDE.md) for multiple folder imports, permissions and removal.
5. An OptiScaler proxy may need `WINEDLLOVERRIDES="dxgi=n,b"` before the existing Steam launch command. Preserve other options. The plugin reports the route and logs, but does not rewrite Steam's live VDF files. See [OptiScaler installation](https://github.com/OptiScaler/OptiScaler/wiki/Installation).

Disable restores the original game files while keeping the plugin's prepared package and essential originals needed for enabling again. Remove restores originals and removes the managed record/original store. Removing the Decky plugin itself does not remove game modifications: remove them per game first. Prepared packages and portable dependencies are retained for re-use; they contain local-only network files and must not be uploaded. They can be deleted when no managed game needs that version.

## Build and test

Requires Node, pnpm and Python 3.11 or newer. The backend uses only Python's standard library. Older Python versions have a restricted TOML profile parser fallback; current Decky uses a sufficiently recent Python runtime.

```
pnpm install
pnpm typecheck
pnpm build
python3 tests/test_backend.py
pnpm test:frontend
python3 -m unittest discover -s tests -p 'test_*.py'
pnpm audit --audit-level=low
python3 scripts/package.py
```

## Verification boundaries

Tests cover synthetic file/API fixtures, transactions, conflict detection, safe extraction, library imports and source-aware diagnostics. Real rendering depends on game, Proton, driver and upstream HelixSR version. Recent logs are evidence of the current process only when their timestamp is after its start; visual quality, controller navigation, frame pacing and prolonged stability require device testing. The plugin never labels static candidates as proven compatible. Anti-cheat detection is conservative but cannot enumerate every proprietary protection system.

This plugin is independent of the HelixSR, OptiScaler and Decky projects. It cannot make unsupported renderers compatible, cannot inject into arbitrary native Vulkan/Linux titles, and cannot guarantee zero defects across all games.

## Plugin updates

Open **Plugin updates**, check for updates and choose **Download plugin update**. Downloading alone does not install it: press **Update** in Decky's confirmation and wait for the plugin to reload. Verify **Current plugin** afterward. If the screen closes, choose **Open update confirmation**; it reuses the verified ZIP and cancels the previous native request. To abandon a downloaded update, close the native screen and choose **Cancel downloaded update**. If installation status is unresolved, restart Decky before retrying. Restart invalidates orphaned download prompts. Older plugin versions label the download button **Update Decky plugin** and require the same native confirmation.

Automatic checks run on startup and once a day and only notify you. They never silently replace the plugin. Network failures retain an explicit error; automatic retries wait an hour. If the installer bridge is unavailable, use the release ZIP through Decky Settings → Developer. Game payload updates use **Check latest HelixSR version** and **Update this game's HelixSR** beside the game and release selection. These checks follow current release metadata without fixed plugin-version URLs.

## Import launcher games

Scroll to **Import games**, choose **Import Games From**, select **Heroic Games Launcher**, **Lutris**, **Legendary**, **Steam non-Steam shortcuts** or **All supported launchers**, then choose **Import Now**. This reads local installed-game records and refreshes compatibility. Heroic's installed Epic, GOG and Amazon records are supported. Games you own but have not installed are not imported. Existing Steam entries keep their Steam identity when a launcher points to the same folder. Importing does not install HelixSR; select an installation candidate in **Game**, then use **Install HelixSR**.

Custom launcher locations, Heroic sideload apps and shortcut wrappers may need **Manage Games Folders → Add Games Folder**. The selected launcher and last import result survive closing the Quick Access panel; a plugin reload resets them. Detection warnings appear in **Discovery notes**.

## Bug reports

Use the [bug-report form](https://github.com/dawoodtogoo2020-code/HelixSR-Decky/issues/new?template=bug_report.yml). Reports are assigned to the project owner. Include the game, plugin and HelixSR versions, Proton, renderer, OptiScaler/FG setup and steps to reproduce. A short sanitized log excerpt is optional. GitHub issues are public: omit account information and private paths, and never attach generated weights, kernels or prepared packages. No email address is required.

This is an initial beta. Per-game gameplay compatibility remains dependent on the renderer, Proton and HelixSR version. Installation candidates are not a guarantee of rendering quality or prolonged stability.

## Standalone desktop app

The native Linux AppImage is available separately from Decky. Follow the [desktop guide](DESKTOP_GUIDE.md) for download, installation, launcher imports and updates. It targets x86_64 SteamOS and Linux without administrator access. See the guide for hardware testing limits. Update Decky to 0.1.4 or newer before using both managers on the same game.

## Special thanks

**[Deck Wizard](https://www.youtube.com/c/DeckWizard)** (DeckWiz) tests HelixSR Decky across several Steam Decks and many games, and that feedback led to the one-time network build in 0.1.42.

Videos showcasing the plugin and game tests are on [Deck Wizard's YouTube channel](https://www.youtube.com/c/DeckWizard):

* [NVIDIA DLSS on Steam Deck Is HERE! Ultimate Setup Guide!](https://www.youtube.com/watch?v=lI_TUm_fPKU) (11 November 2026): installing Decky Loader and HelixSR Decky, first-time setup, restoring or removing HelixSR, Cyberpunk 2077 and Stellar Blade setup, Lossless Scaling frame generation, and tests in Cyberpunk 2077, God of War Ragnarök, Resident Evil Requiem and Stellar Blade.
