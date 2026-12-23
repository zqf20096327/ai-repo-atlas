# ganeshmshetty/openclip

⭐ 938 · Swift · AGPL-3.0 · 推送 2026-12-22 · [GitHub](https://github.com/ganeshmshetty/openclip) · [官网](https://getopenclip.app) · 个人维护

**macOS 选中文本动作弹窗：转换文本、跑脚本或调 AI**

面向 macOS 用户的开源文本操作弹窗：在任意应用中选中文本后弹出上下文动作条，支持大小写转换、搜索、复制/剪切、数学求值、shell/AppleScript/JavaScript 扩展脚本和快捷方式触发。AI 动作为可选功能，可将文本交给本地 Ollama 模型、Apple Intelligence 或 OpenAI/Anthropic API 处理。通过 Homebrew cask 或 dmg 安装，也可从源码构建（Swift 6，macOS 14+）。声明零遥测、全本地执行。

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

- 选中文本即弹出上下文动作条（转换、搜索、数学、脚本）
- JavaScript/Shell/AppleScript/URL scheme 编写扩展，含 Extension Store
- 可选 AI 动作：本地 Ollama、Apple Intelligence 或 OpenAI/Anthropic key
- ⌥⌘C 模糊搜索动作目录；零遥测、100% 本地执行

## 适用场景

- 在任意应用中对选中文字一键转换格式或查词
- 把选中文本发给本地 Ollama 模型做处理
- 用自定义脚本扩展属于自己的文本动作

## 场景标签

 · 领域:效率工具/桌面应用

## 证据(README 行号)

> L16: Select text in any app, and OpenClip pops up with contextual actions — transform text, run shell scripts, trigger s
> L36: - **Optional AI actions**: Run text through local Ollama models, Apple Intelligence, or OpenAI/Anthropic keys.

## 星数曲线

```mermaid
xychart-beta
    title "ganeshmshetty/openclip 星数(近 24 点)"
    x-axis ["2026-11-24", "2026-11-25", "2026-11-26", "2026-11-28", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23"]
    y-axis "stars" 811 --> 949
    line [822, 828, 833, 834, 840, 842, 844, 846, 849, 855, 865, 874, 890, 904, 908, 909, 913, 919, 923, 925, 927, 932, 936, 938]
```

2026-11-24 822 → 2026-12-23 938（+116）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-12 · 置信度 high · 依据 README sha `89fb2513b209` · [字段定义](../../DATASET.md)*
