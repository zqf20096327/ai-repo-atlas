# Akunda123/SVIXAGENT

⭐ 43 · JavaScript · MIT · 推送 2026-12-27 · [GitHub](https://github.com/Akunda123/SVIXAGENT) · 个人维护 · 中文 README

**用对话操作 Synthesizer V / Instrument X 工程的 AI 助手**

AKDAgent 是以 DSH（DeepSeek Harness）为底层的桌面助手（Electron 客户端 + 跑在宿主内的 Lua 桥），通过自然语言读写 Synthesizer V Studio（SV1/SV2）与 Instrument X 工程：改音符、音高线、参数、织体，另含音频分析与分离、本地识谱（OMR）、乐谱导入、旋律/和声生成等 44 项功能，共 53 个 MCP 工具。需用户自行配置模型 API 密钥或订阅登录；Windows/macOS 提供安装包，也可作为 DSH 插件安装。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 53 个 MCP 工具通过对话直接读写 SV/IX 工程（音符、音高线、参数、织体）
- 本地离线音频分析/人声伴奏分离与识谱（OMR 引擎悦谱 Dolce，MIT）
- 12 个内置模型提供方预设与六家订阅账号免密钥登录
- 三档本地语音输入模型，全程本机识别

## 适用场景

- 用对话批量编辑音符、参数与音高线而不逐个手改
- 把音频/乐谱图片转成工程中的音符轨
- 为已有旋律生成和声与伴奏织体

## 场景标签

`AI 助手` · 领域:对话与助手

## 证据(README 行号)

> L3: > **以 DSH（DeepSeek Harness）为底层、用对话操作 Synthesizer V Studio / Instrument X 的智能助手。**
> L7: 你说人话，它替你动手：看得懂你的工程（当前在哪条轨/组、选中了哪些音符、伴奏是什么和弦），
> L8: 并直接改工程里的音符、音高线、参数与织体。

## 星数曲线

```mermaid
xychart-beta
    title "Akunda123/SVIXAGENT 星数(近 10 点)"
    x-axis ["2026-11-08", "2026-12-06", "2026-12-15", "2026-12-17", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-29"]
    y-axis "stars" 32 --> 44
    line [33, 34, 35, 36, 37, 39, 41, 42, 43, 43]
```

2026-11-08 33 → 2026-12-29 43（+10）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-28 · 置信度 high · 依据 README sha `904560a25d82` · [字段定义](../../DATASET.md)*
