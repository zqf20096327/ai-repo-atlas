# mebokihq/meboki

⭐ 77 · Swift · GPL-3.0 · 推送 2026-12-09 · [GitHub](https://github.com/mebokihq/meboki) · [官网](https://meboki.com/) · 组织维护

**macOS 本地私有语法检查器：开源 LLM 在本机改写英文**

菜单栏应用，通过系统辅助功能读取任意应用文本框中的英文，用开源模型标注并修复拼写与语法错误，文本不出本机。默认经打包的 llama.cpp 服务器运行 Gemma 4，macOS 26 可用 Apple 端上模型免下载；也可选填自己的 OpenRouter/OpenAI key 走云端（默认关闭）。随打随查或 ⌃⌥G 手动触发，支持美/英式英语与按应用开关。需 Apple Silicon、macOS 14+、约 5 GB 磁盘。签名版应用带 7 天试用，之后部分功能需购买许可；GPL-3.0 源码可自行构建。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `viral` | GPL-3.0 |
| 部署形态 | `None` |  |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 本地 llama.cpp 服务器运行 Gemma 4，离线可用，文本不离开 Mac
- 任意应用内生效：原生文本框、Safari、Chrome、Gmail/Notion/Slack 等
- 可选 Apple 端上模型（macOS 26，免下载）或自带 key 的 OpenRouter/OpenAI 云端
- 按应用 On/Casual/Off、波浪线分类标注、快捷键与多种弹窗样式

## 适用场景

- 不想把文字上传云端地在 Mac 上校对英文
- 在邮件、Notion、Slack 等各种应用里随打随改语法
- 离线环境下用本地模型做拼写和语法检查

## 场景标签

`AI 写作` · 领域:内容生成

## 证据(README 行号)

> L6:  An open-source AI model runs on your Mac and fixes your English in any app. Your text never leaves your Mac.
> L18: - **Runs on your Mac:** Gemma 4 through a bundled llama.cpp server. Works offline after the model download.
> L75: The source code is free under GPL-3.0. The signed app from meboki.com has a 7-day full trial, counting only days yo

## 星数曲线

```mermaid
xychart-beta
    title "mebokihq/meboki 星数(近 20 点)"
    x-axis ["2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17"]
    y-axis "stars" 0 --> 84
    line [4, 10, 11, 18, 22, 27, 28, 29, 31, 33, 38, 50, 55, 61, 67, 68, 72, 73, 77, 77]
```

2026-11-22 4 → 2026-12-17 77（+73）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-06 · 置信度 high · 依据 README sha `a6b2be63fcc4` · [字段定义](../../DATASET.md)*
