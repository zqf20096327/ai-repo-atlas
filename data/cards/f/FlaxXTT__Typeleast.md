# FlaxXTT/Typeleast

⭐ 125 · Swift · GPL-3.0 · 推送 2026-12-04 · [GitHub](https://github.com/FlaxXTT/Typeleast) · [官网](https://typeleast.promptking.workers.dev) · 个人维护 · 中文 README

**给 Mac/Win 用户的本机语音听写与翻译工具**

TypeLeast 是一款开源桌面应用：按快捷键说话，语音在本机识别（SenseVoice/sherpa-onnx），可再经文本模型整理后直接粘贴到光标处，另支持选中文本的快捷翻译与 Skill/MCP 管理面板（Harness EQ）。免费无账号、无听写配额；本地识别搭配本地 Ollama 可完全避免按次 API 费用。要求 Apple silicon + macOS 14 及以上或 Windows 11 x64，官网提供安装包与搭建指南，采用 GPL-3.0 许可。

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

- 按一下快捷键说话、再按写入光标处的本机听写流程
- 支持本地语音识别与本地 Ollama，避免按次 API 计费
- 选中文本快捷翻译（Quick Translate）
- Harness EQ 面板导入管理 Skill 与 MCP 条目

## 适用场景

- 在任何应用的光标处语音输入文字，替代打字
- 选中一段文本快捷翻译成指定语言
- 语音口述后用自有 API Key 的模型整理成通顺文稿

## 场景标签

`语音识别` · 领域:感知与多模态

## 证据(README 行号)

> L9:  Press your dictation shortcut, speak, then press again. A clean draft appears at the cursor.
> L15:  TypeLeast architecture. Swift records audio and routes it to local MLX or cloud Doubao recognition. Node.js can cl
> L43: Choose a local or cloud text model in **Settings → Model** for translation. If you use a cloud provider for speech 

## 星数曲线

```mermaid
xychart-beta
    title "FlaxXTT/Typeleast 星数(近 9 点)"
    x-axis ["2026-10-31", "2026-11-01", "2026-11-02", "2026-11-08", "2026-11-10", "2026-11-16", "2026-11-25", "2026-12-04", "2026-12-05"]
    y-axis "stars" 37 --> 133
    line [45, 52, 66, 121, 122, 123, 124, 125, 125]
```

2026-10-31 45 → 2026-12-05 125（+80）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-05 · 置信度 high · 依据 README sha `947fbc276b92` · [字段定义](../../DATASET.md)*
