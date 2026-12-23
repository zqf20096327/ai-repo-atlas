# vinta/pangu.js

⭐ 4,877 · TypeScript · MIT · 推送 2026-12-13 · [GitHub](https://github.com/vinta/pangu.js) · [官网](https://chrome.google.com/webstore/detail/paphcfdffjnbcgkokihcdjliihicmbpd) · 个人维护 · 中文 README

**为中英混排文本自动插入空格的 JS 库与 Chrome 扩展**

提供在 CJK 与半形英文、数字、符号之间插入空格的功能，分发形态包括 Chrome 扩展、JavaScript 库（浏览器 ESM/UMD 构建与 Node.js 包）和 CLI。扩展内置 AI Spacing：对正则无法区分的歧义符号（如 +/-）调用 Chrome 内置 Prompt API，在本机运行 Gemini Nano 做语义判断，完全离线。库针对 HTML 网页与纯文本设计，README 明确指出不应用于 Markdown 文档。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- Chrome 扩展为浏览的每个网页自动插入中英文间空格
- AI Spacing 使用 Chrome 内置 Prompt API 在本机运行 Gemini Nano，离线执行
- 提供 pangu/browser 的 DOM-aware 构建（spaceNode/autoSpacePage）与 Node.js、CLI 入口
- 同一项目另有 pangu.py/go/java 等多语言实现

## 适用场景

- 给网页浏览时的中英混排内容自动加空格
- 在 Node.js 或浏览器项目中处理纯文本排版
- 在命令行对文本片段做盘古之白间距处理

## 场景标签

 · 领域:文本处理/浏览器工具

## 证据(README 行号)

> L59: Regex rules can't distinguish semantic nuances like these, so the extension asks an LLM. It uses Chrome's built-in 
> L65: Opinionated paranoid text spacing: automatically inserts whitespace between CJK (Chinese, Japanese, Korean) and ANS

## 星数曲线

```mermaid
xychart-beta
    title "vinta/pangu.js 星数(近 16 点)"
    x-axis ["2026-11-24", "2026-11-25", "2026-11-26", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-15", "2026-12-16", "2026-12-22", "2026-12-23"]
    y-axis "stars" 4858 --> 4882
    line [4860, 4861, 4863, 4864, 4866, 4867, 4865, 4866, 4868, 4871, 4873, 4877, 4880, 4879, 4878, 4877]
```

2026-11-24 4,860 → 2026-12-23 4,877（+17）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-06 · 置信度 high · 依据 README sha `7254b0517817` · [字段定义](../../DATASET.md)*
