# Ray-zuo/DeepDive

⭐ 31 · Python · MIT · 推送 2026-12-16 · [GitHub](https://github.com/Ray-zuo/DeepDive) · [官网](https://www.apidetect.top/deepdive/) · 个人维护 · 中文 README

**Windows 原生 AI 桌面 Agent：语音常驻+UIA 感知+MCP**

基于 Freefall（MIT）重构扩展的 Windows 10/11 原生桌面 Agent，以 PySide6 独立应用发布。提供常驻连续语音监听（内置 faster-whisper 离线转录及 OpenAI 兼容远程 STT）、Win32/UIA 混合感知与 4 档速度/精度配置、桌面宠物形态、屏幕标注涂鸦、双 Esc 紧急中止等安全护栏；同时以 MCP server 形式暴露 9 个低延迟桌面工具，可被 DeepSeek Harness 等接入。API key 由用户自填，存于本地 settings.json，不硬编码。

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

- 零安装独立 exe，模型供应商与 API key 用户自选自填
- faster-whisper 离线语音常驻监听，队列化执行命令
- Win32+缓存 UIA 混合感知，4 档一键速度/精度配置
- Fast Windows MCP server 暴露 9 个桌面工具供外部 Agent 调用

## 适用场景

- 用语音或文本指挥 AI 操作 Windows 桌面完成任务
- 把本机桌面控制能力通过 MCP 接入其他 AI Agent
- 本地运行 Ollama 等免费模型驱动桌面自动化

## 场景标签

`GUI 自动化` `语音识别` · 领域:效率与自动化

## 证据(README 行号)

> L5:  Native Windows AI Desktop Agent · Always-On Voice · Cached UIA Perception · Floating Pet · Fast Windows MCP
> L15: > DeepDive is built upon **Freefall** (created by **Walid Boulanouar** and the Freefall contributors, licensed unde
> L69: - **DeepSeek** (`deepseek:deepseek-flash`, `deepseek-thinking:deepseek-flash`, etc.)

## 星数曲线

```mermaid
xychart-beta
    title "Ray-zuo/DeepDive 星数(近 8 点)"
    x-axis ["2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-30", "2026-12-31"]
    y-axis "stars" 20 --> 33
    line [21, 27, 28, 30, 31, 32, 31, 31]
```

2026-12-18 21 → 2026-12-31 31（+10）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 high · 依据 README sha `babfa4da0093` · [字段定义](../../DATASET.md)*
