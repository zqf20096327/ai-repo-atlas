# FlaxXTT/Typeleast

⭐ 125 · Swift · GPL-3.0 · 推送 2026-12-07 · [GitHub](https://github.com/FlaxXTT/Typeleast) · [官网](https://typeleast.promptking.workers.dev) · 个人维护 · 中文 README

**按快捷键语音输入、本机识别并写入光标处的桌面听写工具**

TypeLeast 是 macOS 与 Windows 11 的开源听写应用：按听写快捷键说话后再按一次，经语音识别与文本整理后的文字直接插入光标处。识别支持本机 MLX/sherpa-onnx 路径，也可选用云端识别；整理与翻译环节由用户自配的大模型 API Key 或本地 Ollama 完成。另提供选中文本快捷翻译（Quick Translate）与 Skill/MCP 条目管理（Harness EQ），支持多界面语言。免账号、无听写配额，GPL-3.0 许可，提供 macOS 与 Windows 安装包。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `viral` | GPL-3.0 |
| 部署形态 | `None` |  |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 按键说话、再按写入光标的全局听写流程
- 本机语音识别，可搭配本地 Ollama 避免按次 API 计费
- 选中文本快捷翻译，输出语言可配置
- Harness EQ 支持导入 Skill 与 MCP 条目并按需调用

## 适用场景

- 在任何应用的光标处用语音快速输入文字
- 选中一段文本后快捷翻译成指定语言
- 离线场景下用本机识别加本地模型完成语音输入

## 场景标签

`语音识别` · 领域:感知与多模态

## 证据(README 行号)

> L9:  Press your dictation shortcut, speak, then press again. A clean draft appears at the cursor.
> L15:  TypeLeast architecture. Swift records audio and routes it to local MLX or cloud Doubao recognition. Node.js can cl
> L17: **Free to use.** TypeLeast requires no account or subscription and sets no dictation quota. Use on-device speech re

## 星数曲线

```mermaid
xychart-beta
    title "FlaxXTT/Typeleast 星数(近 5 点)"
    x-axis ["2026-11-13", "2026-11-16", "2026-11-25", "2026-12-04", "2026-12-12"]
    y-axis "stars" 121 --> 126
    line [122, 123, 124, 125, 125]
```

2026-11-13 122 → 2026-12-12 125（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-09 · 置信度 high · 依据 README sha `eba619454245` · [字段定义](../../DATASET.md)*
