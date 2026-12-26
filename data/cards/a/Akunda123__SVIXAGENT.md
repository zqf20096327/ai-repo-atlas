# Akunda123/SVIXAGENT

⭐ 41 · JavaScript · MIT · 推送 2026-12-23 · [GitHub](https://github.com/Akunda123/SVIXAGENT) · 个人维护 · 中文 README

**给 Synthesizer V/Instrument X 用户的对话式 AI 编曲助理**

以 DSH（DeepSeek Harness）为底层、通过自然语言操作 Synthesizer V Studio（SV1/SV2）与 Instrument X 的桌面助手，Electron 客户端提供悬浮球与宿主侧栏面板两种对话入口，经部署到宿主 scripts 目录的 Lua 桥读写工程。覆盖 44 项功能：音频分析与分离、对轨、工程文件生成与编辑、音符批量编辑、旋律与和声生成、对位填词与歌词复核、音素与说唱处理、音高线、参数、IX 织体与技法标注、声库编辑、乐谱图片识别。需自填模型提供方 API 密钥或用订阅登录；桥需每次进宿主手动运行一次。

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

- 53 个 MCP 工具 + Lua 桥 32 个 op，读写 SV/IX 工程
- 音频分析、人声/伴奏分离与识谱（OMR）全程本地运行
- 44 项功能含旋律/和声生成、对位填词、说唱音素专项
- 12 个内置模型提供方预设与六家订阅免密钥登录

## 适用场景

- 用对话批量改音符、参数与音高线，替代手工逐项调整
- 把乐谱图片或 MusicXML 导入成 SV 工程
- 从伴奏音频扒和弦并铺 IX 织体
- 给已有旋律配和声、对位填词并复核倒字/韵脚

## 场景标签

`AI 助手` · 领域:对话与助手

## 证据(README 行号)

> L3: > **以 DSH（DeepSeek Harness）为底层、用对话操作 Synthesizer V Studio / Instrument X 的智能助手。**
> L20: **AKDAgent 是一个以 DSH 为底层、用对话操作 Synthesizer V Studio / Instrument X 的智能助手。**
> L187: 共 **44 项**，按主题分 11 类。哪个功能在哪个宿主可用有差异，见 §4.1；**ACE Studio 单列一章**（§五）。

## 星数曲线

```mermaid
xychart-beta
    title "Akunda123/SVIXAGENT 星数(近 9 点)"
    x-axis ["2026-11-02", "2026-11-06", "2026-11-08", "2026-12-06", "2026-12-15", "2026-12-17", "2026-12-24", "2026-12-25", "2026-12-26"]
    y-axis "stars" 28 --> 42
    line [30, 29, 33, 34, 35, 36, 37, 39, 41]
```

2026-11-02 30 → 2026-12-26 41（+11）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-25 · 置信度 high · 依据 README sha `7e0af023f05e` · [字段定义](../../DATASET.md)*
