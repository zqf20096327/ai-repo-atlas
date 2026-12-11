# ganeshmshetty/openclip

⭐ 890 · Swift · AGPL-3.0 · 推送 2026-12-10 · [GitHub](https://github.com/ganeshmshetty/openclip) · [官网](https://getopenclip.app) · 个人维护

**macOS 选中文本动作弹窗，可调用 AI 与自定义脚本**

一个开源的 macOS 文本动作弹窗工具：在任意应用中选中文本后弹出上下文操作栏，支持大小写转换、搜索、复制/剪切、数学求值、运行 Shell/AppleScript/JavaScript 脚本及 URL scheme 触发快捷指令；AI 动作为可选项，可将选中文本交给本地 Ollama 模型、Apple Intelligence 或 OpenAI/Anthropic API 处理。通过 `~/.openclip/extensions/` 目录和内置 Extension Store 支持扩展管理，用 Swift 6 编写，无遥测、本地执行。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `viral` | AGPL-3.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 选中文本即弹出上下文动作栏，含变换、搜索、数学、自定义脚本
- 可选 AI 动作：本地 Ollama、Apple Intelligence 或 OpenAI/Anthropic
- 扩展用 JavaScript/Shell/AppleScript/URL scheme 编写，带 Extension Store
- 零遥测、100% 本地执行；提供 ⌥⌘C 模糊搜索动作面板

## 适用场景

- 选中文本后快速做大小写转换、复制、搜索或算式求值
- 给选中文本接本地大模型做改写/翻译等 AI 处理
- 用自定义脚本扩展自己的文本工作流

## 场景标签

 · 领域:开发者工具/桌面效率

## 证据(README 行号)

> L16: Select text in any app, and OpenClip pops up with contextual actions — transform text, run shell scripts, trigger s
> L36: - **Optional AI actions**: Run text through local Ollama models, Apple Intelligence, or OpenAI/Anthropic keys.

## 星数曲线

```mermaid
xychart-beta
    title "ganeshmshetty/openclip 星数(近 24 点)"
    x-axis ["2026-11-12", "2026-11-13", "2026-11-14", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-28", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-11"]
    y-axis "stars" 749 --> 902
    line [761, 762, 765, 771, 799, 803, 808, 815, 818, 821, 822, 828, 833, 834, 840, 842, 844, 846, 849, 855, 865, 874, 890, 890]
```

2026-11-12 761 → 2026-12-11 890（+129）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-11 · 置信度 high · 依据 README sha `2d42bf7fcc80` · [字段定义](../../DATASET.md)*
