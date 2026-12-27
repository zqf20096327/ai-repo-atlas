# Anil-matcha/open-skydive

⭐ 4,922 · Python · MIT · 推送 2026-12-24 · [GitHub](https://github.com/Anil-matcha/open-skydive) · 个人维护

**语音与屏幕驱动的桌面自动化 agent：说话即操作 Mac/Win/Linux**

开源的语音加屏幕 agent：截取屏幕画面流并监听语音或文本指令，由规划模型逐行生成鼠标键盘命令，经安全门校验后在本机执行，循环至任务完成。支持 OpenAI/Anthropic/Google/OpenRouter/DeepSeek 的 API key、本地模型，或经由 Codex/Claude Code CLI 复用现有订阅。提供 Dry-run/Background/Drive/Guide 四种模式、本地语音转写模型（parakeet/canary/whisper）、MCP 服务器接口。默认 dry-run，Esc 双击停止，无遥测，日志留在本地。macOS 提供 DMG，Windows 提供 MSI，Linux 提供 AppImage，亦可从源码构建。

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

- 语音+屏幕截图驱动的鼠标键盘自动化，支持逐条命令安全门校验
- 多模型接入：API key、本地模型（ollama/lmstudio/vllm/rapid-mlx）、订阅 CLI 通道
- 本地语音转写模型下载与管理（parakeet:v3 等 4 种，250MB–1.1GB）
- 安全设计：默认 dry-run、Esc 双击停止、拒绝危险 shell、密码字段不读取

## 适用场景

- 用语音让电脑执行打开应用、翻页、输入等桌面操作
- 在不愿把屏幕数据发往云端的场景下用本地模型运行 agent
- 通过 MCP 服务器把桌面控制能力接入其他 agent 工具链

## 场景标签

`GUI 自动化` · 领域:效率与自动化

## 证据(README 行号)

> L7: Open Skydive is an open-source voice-and-screen agent. It watches your screen, listens to you (or reads what you typ
> L120: 1. A change-gated, downscaled stream of screenshots and your request go to the planner model.

## 星数曲线

```mermaid
xychart-beta
    title "Anil-matcha/open-skydive 星数(近 10 点)"
    x-axis ["2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27"]
    y-axis "stars" 3807 --> 5023
    line [3908, 4101, 4229, 4439, 4601, 4691, 4777, 4835, 4888, 4922]
```

2026-12-18 3,908 → 2026-12-27 4,922（+1,014）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-24 · 置信度 high · 依据 README sha `437629eaf977` · [字段定义](../../DATASET.md)*
