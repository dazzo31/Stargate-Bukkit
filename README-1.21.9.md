# Stargate-Bukkit for Minecraft 1.21.9

This is a fork of [Stargate-Bukkit](https://github.com/stargate-rewritten/Stargate-Bukkit) updated for compatibility with Paper/Spigot 1.21.9.

## Changes Made

### Dependency Updates
- **Paper API**: Updated from `1.20.6-R0.1-SNAPSHOT` to `1.21.9-R0.1-SNAPSHOT`
- **BKCommonLib**: Updated from `1.20.6-v1` to `1.21-v1`
- **MockBukkit**: Temporarily disabled for testing (commented out) as version `3.137.4` for 1.21 doesn't exist yet

### Build Instructions

1. Clone this repository:
   ```bash
   git clone https://github.com/[your-username]/Stargate-Bukkit.git
   cd Stargate-Bukkit
   ```

2. Build the plugin (tests are skipped due to MockBukkit compatibility):
   ```bash
   mvn clean package -Dmaven.test.skip=true
   ```

3. The compiled JAR will be in the `target` directory

### Installation

1. Stop your server
2. Back up your existing Stargate plugin (if any)
3. Copy the generated JAR from `target/` to your server's `plugins` folder
4. Start your server

### Tested On
- **Server**: Paper 1.21.9-41-dev
- **Java**: OpenJDK 21.0.8 (Microsoft build)
- **Date**: October 2025

### Known Issues
- Unit tests are currently disabled due to MockBukkit dependency incompatibility
- This is a quick compatibility fix; thorough testing in production environments is recommended

### Migration Notes
- The plugin will automatically migrate data from legacy Stargate versions
- Your portal data will be preserved during the upgrade
- Legacy data is backed up to `plugins/stargate/debug/legacy`

### Compatibility Warning
When first running, you may see a message about upgrading from a fork with non-standard features. You can:
- Run `/sg parityconfirm` to install compatibility modules
- Run `/sg parityreject` to skip compatibility modules

### Credits
- Original plugin by [stargate-rewritten team](https://github.com/stargate-rewritten/Stargate-Bukkit)
- 1.21.9 compatibility update by [your name]

### License
This project maintains the same license as the original Stargate-Bukkit project.

### Support
This is an unofficial fork for 1.21.9 compatibility. For official support, please visit the [original repository](https://github.com/stargate-rewritten/Stargate-Bukkit).

---
⚠️ **Note**: This is a temporary compatibility fork. Once the official repository updates to support 1.21.9, it's recommended to switch back to the official version.