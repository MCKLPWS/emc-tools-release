# EarthMC Tools

[中文](#中文) | [English](#english)

---

## 中文

EarthMC Tools 是一款 EarthMC Minecraft 服务器的桌面辅助工具，提供废城监控、废城预测、野地玩家追踪、自定义查询等功能，并可与游戏内 Mod 联动实现一键传送、地图跳转等操作。

### ✨ 核心功能

| 功能 | 说明 |
|------|------|
| 🏚️ 废城监控 | 实时拉取荒废城镇，生成 Excel 报告与历史快照 |
| 🔮 废城预测 | 基于市长/议员离线时间预测即将废城的城镇 |
| 🌲 野地玩家 | 采集在线野地玩家，匹配附近传送点 |
| 🔍 自定义查询 | 按坐标/城镇名/玩家名查询附近传送点和玩家 |
| 🎮 Mod Bridge | 与游戏内 Mod 联动，一键传送、地图跳转、路径点导入 |
| 📡 一键传送 | 点击传送按钮自动发送 `/t spawn` 或 `/n spawn` 命令 |
| 🎁 VP 预测 | 实时追踪 Vote Party 进度，预测触发时间 |
| 🔐 授权系统 | 启动时验证正版 MC 账号，管理员可审核申请 |
| 🌐 国际化 | 支持中文/英文界面，全时区可选 |
| 🔄 自动更新 | 启动时检查新版本，自动下载安装 |

### 📥 下载安装

1. 前往 [Releases](https://github.com/MCKLPWS/emc-tools-release/releases) 下载最新版 zip 文件
2. 解压得到 `EarthMC-Tools.exe` 和 `earthmc-map-addon-*.jar`
3. 双击 `EarthMC-Tools.exe` 启动工具
4. 将 `.jar` 文件放入 Minecraft 的 `mods` 目录（需要 Xaero's WorldMap）

### 🎮 配套 Mod

工具的 Mod Bridge 功能需要安装 **EarthMC-Map-Addon** mod（zip 包内附带）：
- 适用于 Minecraft 26.1.2 (Fabric)
- 依赖：Xaero's WorldMap
- 功能：一键传送、地图跳转、路径点导入、游戏内通知

### ⚙️ 使用要求

- Windows 10/11
- Minecraft Java Edition 26.1.2（Mod Bridge 功能）
- 正版 Minecraft 账号（授权验证）
- 网络连接（拉取 EarthMC API 数据）

---

## English

EarthMC Tools is a desktop companion tool for the EarthMC Minecraft server, featuring ghost town monitoring, ruin prediction, wilderness player tracking, custom queries, and in-game Mod Bridge integration for teleporting and map navigation.

### ✨ Key Features

| Feature | Description |
|---------|-------------|
| 🏚️ Ghost Towns | Real-time abandoned town monitoring with Excel reports |
| 🔮 Predictions | Predict towns at risk of becoming ruins based on mayor/councillor offline time |
| 🌲 Wilderness | Track online wilderness players, match nearby teleports |
| 🔍 Query | Search by coordinates/town name/player name for nearby teleports |
| 🎮 Mod Bridge | In-game integration: one-click teleport, map jump, waypoint import |
| 📡 One-Click TP | Auto-send `/t spawn` or `/n spawn` commands |
| 🎁 VP Prediction | Track Vote Party progress, predict trigger time |
| 🔐 Authorization | Verify Microsoft account on launch, admin can review requests |
| 🌐 i18n | Chinese/English UI, all timezones supported |
| 🔄 Auto Update | Check for new version on startup, auto download and install |

### 📥 Download

1. Go to [Releases](https://github.com/MCKLPWS/emc-tools-release/releases) and download the latest zip
2. Extract to get `EarthMC-Tools.exe` and `earthmc-map-addon-*.jar`
3. Run `EarthMC-Tools.exe`
4. Place the `.jar` file in your Minecraft `mods` folder (requires Xaero's WorldMap)

### 🎮 Companion Mod

The Mod Bridge feature requires **EarthMC-Map-Addon** mod (included in the zip):
- For Minecraft 26.1.2 (Fabric)
- Dependency: Xaero's WorldMap
- Features: one-click teleport, map navigation, waypoint import, in-game notifications

### ⚙️ Requirements

- Windows 10/11
- Minecraft Java Edition 26.1.2 (for Mod Bridge)
- Licensed Minecraft account (for authorization)
- Internet connection (for EarthMC API data)
