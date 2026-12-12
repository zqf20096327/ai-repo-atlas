# madmicrowave/mobile-agent-control

⭐ 3 · JavaScript · MIT · 推送 2026-12-11 · [GitHub](https://github.com/madmicrowave/mobile-agent-control) · [官网](https://domonk.com) · 个人维护

**macOS 菜单栏应用：通过 Telegram 远程操控本机 AI 编码代理与 CI/CD**

原生 macOS 菜单栏应用（AppKit/SwiftUI 编译，无第三方 npm 依赖），用户在手机 Telegram 上向本机运行的前沿编码代理（Gemini/Claude/DeepSeek/Codex/Aider 等）发送指令与 UI 截图，代理在工作区内修改文件、运行测试、回传 git diff 摘要，用户可追加修正、确认提交推送，并触发 Jenkins/GitHub/Google Cloud Build 的多环境部署与失败日志自动诊断。支持 Direct API 模式下的工具调用代理循环（读/写/编辑文件、执行 shell 命令）。限制：仅支持 macOS 14+，依赖 Telegram Bot 机制，不支持 ADB 手机 UI 自动化。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- Telegram 加密长轮询远程控制，零端口转发/ngrok/VPN
- Direct API 模式内置 read_file/write_file/edit_file/run_command 等工具调用循环
- 接入本地 OpenAI 兼容推理服务器（Ollama/LM Studio/vLLM/LocalAI/Jan）
- CI/CD 失败日志 AI 诊断、自动修复并提示重新部署，支持一键回滚

## 适用场景

- 离开工位时在手机上审查 diff、确认提交与推送
- 出差途中触发 Staging 部署并让 AI 修复构建失败
- 断网云依赖场景下用本地模型离线跑编码代理
- 多工作区切换，每个工作区绑定不同模型与仓库

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L5: **Control your local Mac coding agents (Gemini, Claude, DeepSeek, Codex, Ollama) remotely from your phone via Telegr
> L72: Mobile Agent Control natively supports connecting to any local OpenAI-compatible inference server:
> L83: When you select **Direct API** with your personal local endpoint, `mac.app`'s built-in engine executes an **autonom

## 星数曲线

```mermaid
xychart-beta
    title "madmicrowave/mobile-agent-control 星数(近 2 点)"
    x-axis ["2026-12-04", "2026-12-12"]
    y-axis "stars" 2 --> 4
    line [3, 3]
```

2026-12-04 3 → 2026-12-12 3（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-04 · 置信度 high · 依据 README sha `93a3ecb3037f` · [字段定义](../../DATASET.md)*
