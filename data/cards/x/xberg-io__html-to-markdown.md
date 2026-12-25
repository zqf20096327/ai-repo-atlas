# xberg-io/html-to-markdown

⭐ 907 · HTML · MIT · 推送 2026-12-24 · [GitHub](https://github.com/xberg-io/html-to-markdown) · [官网](https://docs.html-to-markdown.xberg.io) · 组织维护

**多语言 HTML→Markdown 转换库，供开发者在各类语言中调用**

以 Rust 为核心、通过绑定覆盖 16 种语言（含 CLI 与 WASM）的 HTML 转 Markdown 工具：一次 convert() 调用处理未闭合标签、CDATA、嵌套表格、混合编码等脏输入，输出 CommonMark 或 Djot；同一趟还可抽取页面元数据（Open Graph、JSON-LD 等）与结构化表格，并提供 Visitor API 改写转换后的 AST。面向需要在爬取、RAG 预处理、内容迁移管线中做 HTML 清洗的开发者。Rust crate 需 Rust 1.99+。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 16 种语言绑定共享同一 Rust 核心，跨语言输出一致
- 分层解析：字节扫描 → DOM 遍历 → html5ever 修复
- 元数据抽取（Open Graph、Twitter、JSON-LD、microdata、RDFa）
- 提供 CLI（html-to-markdown/h2m）与面向 AI 编码助手的 Agent Skills/插件

## 适用场景

- 为 RAG 管线把爬取到的网页转成 Markdown
- 内容迁移时批量转换含脏标签的存量 HTML
- 抽取网页元数据与表格供下游处理
- 在 AI 编码助手中以插件形式调用转换工具

## 场景标签

`RAG` `文档解析` · 领域:知识与检索

## 证据(README 行号)

> L72: Turn messy, real-world HTML into clean Markdown — from the language you already work in.
> L76: Feed html-to-markdown the HTML you actually have — unclosed tags, CDATA, custom elements, broken entities, nested t
> L243: Install the html-to-markdown plugin from `xberg-io/html-to-markdown`. It ships the html-to-markdown agent skills —

## 星数曲线

```mermaid
xychart-beta
    title "xberg-io/html-to-markdown 星数(近 14 点)"
    x-axis ["2026-11-26", "2026-11-27", "2026-11-30", "2026-12-03", "2026-12-05", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-24", "2026-12-25"]
    y-axis "stars" 888 --> 908
    line [889, 890, 891, 894, 896, 898, 899, 900, 901, 902, 905, 906, 907, 907]
```

2026-11-26 889 → 2026-12-25 907（+18）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-11 · 置信度 mid · 依据 README sha `be230e519f30` · [字段定义](../../DATASET.md)*
