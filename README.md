# Hidden-Meteor

A fork of [Meteor Client](https://github.com/MeteorDevelopment/meteor-client) for Minecraft Fabric, built for anarchy servers with a focus on hiding the fact you are running a modified client.

![Java](https://img.shields.io/badge/Java-25-blue)
![Minecraft](https://img.shields.io/badge/Minecraft-26.3-green)
![Fabric Loader](https://img.shields.io/badge/Fabric%20Loader-0.19.5-orange)
![Fabric API](https://img.shields.io/badge/Fabric%20API-0.162.0%2B26.3-purple)

## Contents

- [About this fork](#about-this-fork)
- [Modules](#modules)
- [Detection hardening](#detection-hardening)
- [Mod spoofing](#mod-spoofing)
- [Usage](#usage)
- [Contributions](#contributions)
- [Licensing](#licensing)
- [Credits](#credits)

## About this fork

Hidden-Meteor keeps the Meteor Client feature set, adds anti-detection modules under the `Anti-detection` category, and spoofs its Fabric metadata and mixins to report as [Lithium](https://github.com/CaffeineMC/lithium-fabric).

## Modules

- **Empty screenshots**: Intercepts F2, temporarily disables active modules and hides the HUD, waits for clean frames, captures the screenshot, and restores the state.
- **Panic**: One-shot cleanup trigger that closes open client screens, disables modules, hides the HUD, clears keybinds and chat history, hides client menu buttons, blocks commands, and sanitizes or deletes logs and crash reports. Supports persisting across restarts.
- **Hide keybinds**: Removes client keybinds from the vanilla Controls screen and `options.txt` while keeping them functional in game. Enabled by default.
- **Fix inconsistencies**: Subtracts 11 from the mod count shown on the title screen to match a clean Lithium install.
- **Resist translation detection**: Blocks server detection via translation key lookups (MC-265322) by returning raw keys for client translation and keybind entries. Enabled by default.
- **No capes**: Disables Meteor capes and blocks cape requests to `meteorclient.com`. Enabled by default.
- **Hide resource packs**: Hides selected resource packs from the pack selection list unless the reveal key is held.

## Detection hardening

- Disables telemetry pings to `meteorclient.com`.
- Removes Meteor version, build, module, and HUD data from crash reports.
- Uses `lithium` names instead of Meteor names for mixin configs, packages, access wideners, and keybind translation keys.
- Disables title screen credits and leaves Discord presence off by default.
- Adds `spoof-visual-size` (on by default) to the `Hitboxes` module so F3+B renders hitboxes at their original unexpanded size.

## Mod spoofing

To change the spoof target from Lithium, update these files:

- `src/main/resources/fabric.mod.json` for mod id, metadata, icon path, entrypoints, mixin list, and access widener
- `src/main/resources/assets/lithium/` to match the target mod id
- `src/main/resources/lithium*.mixins.json` and `src/main/resources/lithium.classtweaker` for mixin configs and access widener
- `src/main/java/meteordevelopment/meteorclient/utils/misc/LogSanitizer.java` (`DENIED_TOKENS`) to strip target tokens from logs and crash reports

## Usage

### Building

1. Clone the repository.
2. Run the build.

```bash
git clone https://github.com/harmfulladvocado/Hidden-meteor
cd hidden-meteor
./gradlew build
```

The built jar is in `build/libs/`.

### Installation

Place the jar in your Fabric `mods` folder and launch the game with Fabric Loader 0.19.5 or newer.

This mod uses the `lithium` mod id, so it cannot be installed alongside the real Lithium optimization mod. Remove Lithium before launching.

## Contributions

Pull requests are welcome when these guidelines are met:

- The license header is present in all Java source files.
- IDE and system files stay in `.gitignore`.
- The existing code style is followed.
- Readability is preferred over compactness.

See the [Google Java Style Guide](https://google.github.io/styleguide/javaguide.html) for reference.

## Licensing

This project is licensed under the [GNU General Public License v3.0](https://www.gnu.org/licenses/gpl-3.0.en.html).

If you use code from this source:

- You must disclose the source code of your modified work and the source code taken from this project.
- You must inform all end users that you are using code from this project.
- Your application must be licensed under the same license.

See [LICENSE](./LICENSE) for the full text.

## Credits

[MeteorDevelopment](https://github.com/MeteorDevelopment) for [Meteor Client](https://github.com/MeteorDevelopment/meteor-client), which this fork is based on

[Cabaletta](https://github.com/cabaletta) and [WagYourTail](https://github.com/wagyourtail) for [Baritone](https://github.com/cabaletta/baritone)

The [Fabric Team](https://github.com/FabricMC) for [Fabric](https://github.com/FabricMC/fabric-loader) and [Yarn](https://github.com/FabricMC/yarn)
