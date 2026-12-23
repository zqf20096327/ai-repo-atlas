# mebokihq/meboki

⭐ 86 · Swift · GPL-3.0 · 推送 2026-12-09 · [GitHub](https://github.com/mebokihq/meboki) · [官网](https://meboki.com/) · 个人维护

**macOS 本地离线语法检查器：本地开源 LLM 纠正任意应用中的英文文本**

macOS 菜单栏应用，通过打包的 llama.cpp 服务器运行 Gemma 4 模型，对任意应用文本框中的拼写与语法错误以下划线标注并给出修正，文本不离开本机；也支持 macOS 26 的 Apple Intelligence 端侧模型，可选接入用户自备的 OpenRouter/OpenAI 密钥启用云端检查。要求 Apple Silicon、macOS 14+、约 5 GB 模型磁盘空间。源码 GPL-3.0 开放，官网签名版提供 7 天试用，部分功能需付费许可。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `viral` | GPL-3.0 |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 通过内置 llama.cpp 服务器本地运行 Gemma 4，下载后离线可用
- 支持任意应用文本框（Safari、Chrome、Gmail、Notion 等），随输入检查或 ⌃⌥G 按需检查
- 支持 Apple Intelligence 端侧模型与可选的自备密钥云端检查（默认关闭）
- 支持美式/英式英语及德、荷、意、西语（beta），按应用开关

## 适用场景

- 在无网络环境下对邮件与文档做本地隐私语法检查
- 按应用设置不同语言与检查模式
- 在 macOS 26 上直接用 Apple Intelligence 零下载检查

## 场景标签

`AI 写作` · 领域:内容生成

## 证据(README 行号)

> L6:  An open-source AI model runs on your Mac and fixes your English (and, in beta, German, Dutch, Italian and Spanish) 
> L18: - **Runs on your Mac:** Gemma 4 through a bundled llama.cpp server. Works offline after the model download.

## 星数曲线

```mermaid
xychart-beta
    title "mebokihq/meboki 星数(近 23 点)"
    x-axis ["2026-11-24", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-22", "2026-12-23"]
    y-axis "stars" 3 --> 93
    line [10, 11, 18, 22, 27, 28, 29, 31, 33, 38, 50, 55, 61, 67, 68, 72, 73, 77, 80, 83, 85, 86, 86]
```

2026-11-24 10 → 2026-12-23 86（+76）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 high · 依据 README sha `feaa625abdca` · [字段定义](../../DATASET.md)*
