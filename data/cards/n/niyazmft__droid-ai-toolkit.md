# niyazmft/droid-ai-toolkit

⭐ 27 · Shell · MIT · 推送 2026-12-19 · [GitHub](https://github.com/niyazmft/droid-ai-toolkit) · [官网](https://github.com/niyazmft/droid-ai-toolkit) · 个人维护

**让非 root Android 手机经 Termux 原生运行多个 AI 工具的工具包**

在非 root Android 设备上经 Termux 安装并托管 OpenClaw、Gemini CLI、n8n、Ollama、Hermes、Nanobot、Pi、Paperclip 等 AI 工具的自动化工具包。它绕过内核 renameat2 限制、修补硬编码路径、按设备内存给出 Node.js/n8n 内存上限建议，并提供交互式 TUI 菜单、PM2/termux-services 进程管理与开机自启脚本。另提供配套 Android APK（Beta，已提交 F-Droid）作为驱动同一 install.sh 的客户端。限制：32 位设备不支持依赖 Rust 编译扩展的工具，Ollama 仅 64 位。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 通过 TUI 菜单安装/修复/卸载多类 AI 工具（AGENTS/WORKFLOWS/UTILITIES/SERVICES 分组）
- PM2 + Termux:Boot 实现服务在重启后恢复
- 配套 Android APK 客户端，经 headless --api 模式驱动同一 install.sh
- 自动检测系统内存并推荐 512MB–2048MB 内存上限

## 适用场景

- 在手机上托管 OpenClaw 网关与 n8n 工作流
- 在 Android 设备本地运行 Ollama
- 安装后通过 PM2 保持服务长期后台运行

## 场景标签

`工作流自动化` `推理引擎` · 领域:效率与自动化

## 证据(README 行号)

> L9: A high-performance, automated toolkit for running AI tools — OpenClaw, Gemini CLI, n8n, Ollama, Hermes, Nanobot, Pi,
> L118: The toolkit uses a nested **TUI** menu. If `gum` (charm.sh) is installed, you get a premium, color-rich interface 
> L124: |**🛠 UTILITIES**|Gemini CLI, Pi Coding Agent, Ollama, GCP Bridge|

## 星数曲线

```mermaid
xychart-beta
    title "niyazmft/droid-ai-toolkit 星数(近 4 点)"
    x-axis ["2026-11-22", "2026-11-23", "2026-12-12", "2026-12-21"]
    y-axis "stars" 24 --> 28
    line [25, 26, 27, 27]
```

2026-11-22 25 → 2026-12-21 27（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-21 · 置信度 mid · 依据 README sha `9e2035d013c1` · [字段定义](../../DATASET.md)*
