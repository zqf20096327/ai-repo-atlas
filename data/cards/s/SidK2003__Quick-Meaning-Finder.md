# SidK2003/Quick-Meaning-Finder

⭐ 25 · Python · MIT · 推送 2026-12-19 · [GitHub](https://github.com/SidK2003/Quick-Meaning-Finder) · 个人维护

**Windows 划词本地 AI 解释工具：随时选中即得释义**

面向 Windows 桌面用户的划词解释工具：在 PDF、浏览器或文档中选中词句段落后，通过快捷键或选区按钮获得通俗解释，可追问、翻译、改写（Quick Ask）。运行机制上优先查内置词典与 AI 缓存，未命中则加载本地 GGUF 模型（llama-server），空闲 240 秒自动卸载；所有查询本地运行、离线可用。提供 Windows 安装包与源码运行方式，也可选择仅装离线词典的免 AI 模式。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 划词即解释/追问/翻译/改写，Ctrl+Shift+Space 与 Ctrl+Alt+Space 快捷键
- 本地 GGUF 模型（Qwen3.5 2B/4B/9B 预设或自选文件），离线运行
- 词典与 AI 缓存优先的查找链路，模型空闲自动卸载
- CPU、CUDA 及 Vulkan（AMD/Intel GPU）多后端，托盘热切换

## 适用场景

- 阅读英文 PDF 时选中难句获取通俗解释
- 离线环境下查词并追问翻译
- 对选中段落提问或要求改写措辞

## 场景标签

 · 领域:桌面工具/效率阅读

## 证据(README 行号)

> L5: Highlight a word, phrase or passage in a PDF, browser or document. Get a plain-language explanation, ask a follow-up
> L13: After setup, lookups work offline. For English explanations, **Explain** checks the built-in dictionary and cached 
> L24:  - **Download a recommended model** offers Qwen3.5 4B (2.74 GB), 2B (1.28 GB), or 9B Q6_K (7.46 GB, requires more r

## 星数曲线

```mermaid
xychart-beta
    title "SidK2003/Quick-Meaning-Finder 星数(近 9 点)"
    x-axis ["2026-12-06", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-20", "2026-12-22"]
    y-axis "stars" 1 --> 27
    line [3, 14, 17, 18, 21, 22, 24, 25, 25]
```

2026-12-06 3 → 2026-12-22 25（+22）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-20 · 置信度 mid · 依据 README sha `89129fc3df76` · [字段定义](../../DATASET.md)*
