# laolarou726/Pawsh

⭐ 61 · Rust · MIT · 推送 2026-12-25 · [GitHub](https://github.com/laolarou726/Pawsh) · [官网](https://pawsh.larou.io) · 个人维护 · 中文 README

**跨平台 GPU 加速终端与远程工作台，可选 AI 助手**

用 Rust + GPUI 构建的 GPU 加速终端模拟器，覆盖 macOS、Windows、Linux。核心终端之外提供 31 个可随时开关的内置插件：SSH/SFTP/Mosh/Serial/Telnet/Docker/Kubernetes 连接、分屏、命令面板、IntelliSense 补全、会话录制、主题与中文界面等。可选 AI 助手默认关闭，需自带 API key 或本地 Ollama，且不会自动执行命令。支持 Homebrew/Winget 等包管理器安装，也可用 cargo 从源码构建，凭据存于系统钥匙串。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 31 个内置插件可在 Preferences 中热开关，支持 --no-plugins 纯核心模式
- SSH/SFTP/Mosh/Docker/Kubernetes/tmux 等多协议统一连接侧边栏
- 可选 BYOK AI 助手（默认关闭，支持本地 Ollama，不自动执行命令）
- 凭据仅存于系统钥匙串，云同步本地加密后上传

## 适用场景

- 运维与开发人员集中管理 SSH、容器与隧道连接
- 需要分屏、补全、会话录制等增强功能的日常终端使用
- 离线或私有环境下用本地 Ollama 提供终端 AI 辅助
- 跨设备/团队加密同步配置、片段与凭据

## 场景标签

 · 领域:开发者工具/终端

## 证据(README 行号)

> L19: Most terminals make you choose between a bare-bones window and a heavy, cluttered app. **Pawsh** gives you a crisp,
> L37: Press `Cmd+K` *(macOS)* or `Ctrl+Shift+K` *(Windows / Linux)* to jump anywhere instantly — connect to saved servers
> L71: All **31 built-in plugins** can be turned on or off live in **Preferences → Plugins** (the AI Assistant is **off by

## 星数曲线

```mermaid
xychart-beta
    title "laolarou726/Pawsh 星数(近 4 点)"
    x-axis ["2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26"]
    y-axis "stars" 17 --> 65
    line [21, 41, 52, 61]
```

2026-12-23 21 → 2026-12-26 61（+40）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 high · 依据 README sha `e2c7e86b6e9e` · [字段定义](../../DATASET.md)*
