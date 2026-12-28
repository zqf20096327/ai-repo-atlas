# Akunda123/SVIXAGENT

⭐ 43 · JavaScript · MIT · 推送 2026-12-27 · [GitHub](https://github.com/Akunda123/SVIXAGENT) · 个人维护 · 中文 README

**给 Synthesizer V / Instrument X 音乐制作者的对话式工程编辑 AI 助手**

基于 DSH（DeepSeek Harness）的桌面客户端（Electron），通过 53 个 MCP 工具与部署在宿主内的 Lua 桥，用自然语言读取并修改 Synthesizer V Studio（SV1/SV2）与 Instrument X 工程中的音符、音高线、参数与伴奏织体，另支持 ACE Studio。功能覆盖音频分析（速度/调性/和弦/人声分离，本地运行）、MusicXML 导入、图片识谱（内置 OMR 引擎悦谱 Dolce，离线）、旋律与和声生成、对位填词与倒字检查、音素替换与说唱声调标注等共 44 项。Windows 提供安装包，macOS 提供 Apple Silicon 版 dmg，也可作为 DSH 插件安装；需自行配置模型提供方的 API 密钥或订阅登录。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 53 个 MCP 工具 + 宿主内 Lua 桥（32 个 op），直接读写工程文件与音符/参数/织体
- 内置本地音频分析：速度/调性/和弦/情绪、人声伴奏分离、人声转谱（本机运行）
- 内置离线识谱（OMR）引擎悦谱 Dolce，谱图转 MusicXML 导入工程
- 支持 12 个内置模型提供方预设与六家订阅账号免密钥登录；语音输入本地识别

## 适用场景

- 用对话批量编辑音符、参数与音高线，替代手工逐项操作
- 从音频扒和弦、对轨、提取参考轨辅助填词
- 把五线谱/简谱图片或 MusicXML 导入为 SV/IX 工程
- 为旋律自动生成和声与伴奏织体（IX）

## 场景标签

 · 领域:音乐制作/桌面工具

## 证据(README 行号)

> L3: > **以 DSH（DeepSeek Harness）为底层、用对话操作 Synthesizer V Studio / Instrument X 的智能助手。**
> L12: |Windows 10+（64 位）· macOS 11+（Apple Silicon）|Synthesizer V Studio **SV1 / SV2** · **Instrument X**（另支持第三方宿主 **ACE S
> L84: - **12 个内置预设**（点一下加一张卡片，各自填自己的密钥）：`openai` · `anthropic` · `google` · `groq` · `mistral` · `openrouter` · `xai` · `

## 星数曲线

```mermaid
xychart-beta
    title "Akunda123/SVIXAGENT 星数(近 10 点)"
    x-axis ["2026-11-07", "2026-11-08", "2026-12-06", "2026-12-15", "2026-12-17", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-28"]
    y-axis "stars" 28 --> 44
    line [29, 33, 34, 35, 36, 37, 39, 41, 42, 43]
```

2026-11-07 29 → 2026-12-28 43（+14）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 high · 依据 README sha `4c5cd5a14357` · [字段定义](../../DATASET.md)*
