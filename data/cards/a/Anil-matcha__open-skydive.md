# Anil-matcha/open-skydive

⭐ 5,082 · Python · MIT · 推送 2026-12-27 · [GitHub](https://github.com/Anil-matcha/open-skydive) · 个人维护

**语音+屏幕操控的桌面 AI agent：你说话，Mac 执行**

开源 voice-and-screen agent，通过截图流加用户请求驱动规划模型生成鼠标键盘命令并逐步执行，覆盖 macOS/Windows/Linux。支持 OpenAI/Anthropic/Google/OpenRouter/DeepSeek API key、本机模型，或经 Codex/Claude Code CLI 复用现有订阅。内置安全门：默认 dry-run、Esc 双击中止、不可逆操作先确认、危险 shell 拒绝、密码字段不读取。提供 MCP 服务器、本地语音转写模型下载与三端客户端（SwiftUI/Rust）。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 截图流+命令循环的 planner-executor 架构，含逐行安全门
- 支持 API key、本地模型及经 Codex/Claude Code CLI 的订阅复用（不读取凭据）
- 本地语音转写模型（parakeet/whisper 等）下载与 SHA-256 校验
- MCP 服务器暴露 openskydive_act 与 typed 控件

## 适用场景

- 用语音让电脑打开应用、搜索、滚动页面
- 多步桌面任务的自动化操作与逐步校验
- 不想把屏幕数据发云端时用本地模型运行

## 场景标签

`GUI 自动化` `语音 Agent` · 领域:效率与自动化

## 证据(README 行号)

> L7:  Open Skydive: a voice-and-screen agent for macOS, Windows and Linux
> L9: Open Skydive is an open-source voice-and-screen agent. It watches your screen, listens to you (or reads what you typ
> L40: |Nothing to send to the cloud|`ollama:`, `lmstudio:`, `vllm:`, `rapid-mlx:` or any OpenAI-compatible server|

## 星数曲线

```mermaid
xychart-beta
    title "Anil-matcha/open-skydive 星数(近 15 点)"
    x-axis ["2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-30", "2026-12-31", "2027-01-01", "2027-01-02"]
    y-axis "stars" 3791 --> 5199
    line [3908, 4101, 4229, 4439, 4601, 4691, 4777, 4835, 4888, 4922, 4961, 5030, 5059, 5082, 5082]
```

2026-12-18 3,908 → 2027-01-02 5,082（+1,174）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 high · 依据 README sha `782ab0fa0ef8` · [字段定义](../../DATASET.md)*
