# SidK2003/TxtSense

⭐ 26 · Python · MIT · 推送 2026-12-29 · [GitHub](https://github.com/SidK2003/TxtSense) · [官网](https://sidk2003.github.io/TxtSense/) · 个人维护

**Windows 划词即得解释的桌面工具，支持本地 AI 与离线词典**

面向 Windows 桌面用户的划词工具：在任何应用中选中文本，通过快捷键或弹窗按钮获得解释、翻译或追问回答。内置离线英文词典优先响应；接入本地 GGUF 模型（llama.cpp server）后可解释段落、翻译、改写与总结，全部在本机运行。提供 Qwen3.5 2B/4B/9B 预设下载，也可指定已有 GGUF 文件。限制：仅支持 64 位 Windows 10/11，非英语查询必须依赖本地 AI，长选区有字符数上限。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | `idea` | |

## 能力要点

- 划词即弹出解释/翻译/追问，全局快捷键 Ctrl+Shift+Space、Ctrl+Alt+Space
- 离线词典与缓存优先，无需联网即可解释英文
- 本地 GGUF 模型（预设 Qwen3.5 4B/2B/9B，或自选模型），CPU/GPU 可切换
- 长选区（1500 字符以上）自动生成通俗摘要，支持最多四轮追问

## 适用场景

- 阅读 PDF 或网页时划词查词义，不切换应用
- 在离线环境下解释、翻译外文短语
- 把复杂英文段落改写成通俗说法
- 隐私敏感场景下本地运行 AI 而不上传文本

## 场景标签

`AI 助手` `AI 写作` · 领域:对话与助手

## 证据(README 行号)

> L3:  Highlight a passage. Get an answer right beside it.
> L6:  Add a local AI model to explain a passage, translate a message or ask a follow-up.
> L29: English explanations check the built-in dictionary and previously cached answers before loading the model. Ask star

## 星数曲线

```mermaid
xychart-beta
    title "SidK2003/TxtSense 星数(近 2 点)"
    x-axis ["2026-12-26", "2027-01-02"]
    y-axis "stars" 25 --> 27
    line [26, 26]
```

2026-12-26 26 → 2027-01-02 26（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 mid · 依据 README sha `24a5e312d6c8` · [字段定义](../../DATASET.md)*
