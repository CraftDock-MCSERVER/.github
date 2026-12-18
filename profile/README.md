# CraftDock

> Minecraft 服务器管理器，专为 Windows Server Core 设计：下载、启动、备份与内网穿透，一个终端界面搞定。

CraftDock 是一个开源的 Minecraft 服务端管理器，提供终端界面（TUI）与网页面板，两者共用同一 daemon 内核，所有操作实时同步。

## 核心特性

- **实例管理**：多实例隔离，配置与日志分目录存放，支持启动、停止、重启、强杀
- **版本与依赖**：内置 MSL / BMCLAPI 等镜像下载，支持 Paper、Purpur、Folia、Fabric、Forge、NeoForge、Quilt、Velocity 等核心，并自动准备官方服务端与安装器
- **Java 运行时**：自动扫描系统 Java，也可一键下载 Temurin JDK
- **终端界面**：无需桌面环境，Server Core 直接可用；卡片式布局与左侧导航
- **网页面板**：浏览器管理实例、终端、文件、配置、备份、玩家、计划任务、模组市场与 Java
- **备份与恢复**：按实例备份，支持世界管理与自动备份计划
- **内网穿透**：内置 Sakura Frp / OpenFrp / ChmlFrp 配置
- **单文件运行**：发布版把依赖打包进 TUI 与 SEA 可执行文件，目标机不需要 `npm install`

## 仓库

- [craftdock](https://github.com/CraftDock-MCSERVER/craftdock) — 主程序（TUI、daemon 与网页面板）
- [官网与文档](https://server-core-mananger.github.io/projects/craftdock/)

## 参与与反馈

- 问题反馈与功能建议：[Issues](https://github.com/CraftDock-MCSERVER/craftdock/issues)
- 源码与贡献：[craftdock](https://github.com/CraftDock-MCSERVER/craftdock)
- 许可：[LICENSE](https://github.com/CraftDock-MCSERVER/craftdock/blob/main/src/LICENSE)

## 致谢

感谢 MCSManager、MSL、MSLX、BMCLAPI、Modrinth、CurseForge、Adoptium、blessed 等开源项目与镜像服务。
