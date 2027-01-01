# vinta/pangu.js

⭐ 4,883 · TypeScript · MIT · 推送 2026-12-31 · [GitHub](https://github.com/vinta/pangu.js) · [官网](https://chrome.google.com/webstore/detail/paphcfdffjnbcgkokihcdjliihicmbpd) · 个人维护 · 中文 README

**中英文/数字间自动加空格的 JS 库与 Chrome 扩展**

在 CJK 字符与半形英文、数字、符号之间自动插入空格的工具，提供 JavaScript 库（支持浏览器 ESM、Node.js、CLI）、Chrome 扩展及多语言移植版本（pangu.py/pangu.go 等）。Chrome 扩展附带 AI Spacing 功能：正则规则无法区分的语义歧义（如「18+」「-273.15」）交给本机运行的 Gemini Nano 判断，通过 Chrome 内置 Prompt API 离线执行。库本体专为 HTML 网页与纯文本设计，明确不适用于 Markdown。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- JavaScript 库支持浏览器 DOM 构建、Node.js 与 CLI 三种使用方式
- Chrome 扩展的 AI Spacing 通过 Prompt API 在本机运行 Gemini Nano，完全离线
- 另有 pangu.py/pangu.go 等多种官方与社区语言移植
- 官方支持 Chrome 扩展，社区提供 Safari 扩展

## 适用场景

- 给浏览的网页自动在中英文之间加空格
- 在 Node.js 项目中对纯文本做盘古之白排版
- 命令行快速对一段文字加空格

## 场景标签

 · 领域:文本处理/浏览器工具

## 证据(README 行号)

> L9: 如果你跟我一樣，每次看到網頁上的中文字和英文、數字、符號擠在一塊，就會坐立難安，忍不住想在它們之間加個空格。這個 Google Chrome 外掛正是你在網路世界走跳所需要的東西，它會自動替你在網頁中所有的中文字和半形的英文、數字、
> L59: Regex rules can't distinguish semantic nuances like these, so the extension asks an LLM. It uses Chrome's built-in 
> L65: Opinionated paranoid text spacing: automatically inserts whitespace between CJK (Chinese, Japanese, Korean) and ANS

## 星数曲线

```mermaid
xychart-beta
    title "vinta/pangu.js 星数(近 15 点)"
    x-axis ["2026-12-03", "2026-12-04", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-15", "2026-12-16", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-28", "2026-12-30", "2026-12-31", "2027-01-01"]
    y-axis "stars" 4864 --> 4885
    line [4865, 4866, 4868, 4871, 4873, 4877, 4880, 4879, 4878, 4877, 4879, 4880, 4882, 4884, 4883]
```

2026-12-03 4,865 → 2027-01-01 4,883（+18）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-31 · 置信度 high · 依据 README sha `7d2a71759de1` · [字段定义](../../DATASET.md)*
