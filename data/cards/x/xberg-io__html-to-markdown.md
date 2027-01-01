# xberg-io/html-to-markdown

⭐ 908 · HTML · MIT · 推送 2026-12-31 · [GitHub](https://github.com/xberg-io/html-to-markdown) · [官网](https://docs.html-to-markdown.xberg.io) · 组织维护

**Rust 核心的 HTML→Markdown 转换库，提供 16 种语言绑定**

以 Rust 为核心的 HTML→Markdown 转换引擎，通过单入口 convert() 将损坏或非规范的 HTML（未闭合标签、CDATA、嵌套表格、混合编码等）转换为 CommonMark 或 Djot，同一转换在各语言间输出一致。同一遍处理可提取页面元数据（Open Graph、Twitter、JSON-LD 等）与结构化表格，并提供 Visitor API 用于改写转换后的 AST，支持标准/严格/宽松预处理预设。README 未提供 docker 方式，Rust crate 需 Rust 1.99+，PHP 为原生扩展需用 PIE 安装。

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

- 16 种语言绑定共享同一 Rust 核心，跨语言输出字节一致
- 处理未闭合标签、CDATA、嵌套表格等真实 HTML 输入
- 同遍提取 Open Graph、Twitter、JSON-LD 等元数据
- 提供 CLI（cargo/brew/scoop 安装）与 Agent Skills 插件包

## 适用场景

- 为 RAG 流水线做网页正文抽取与文本预处理
- 爬虫结果批量转换为 Markdown 存储
- 在多语言技术栈中统一 HTML 内容转换逻辑

## 场景标签

`文档解析` · 领域:知识与检索

## 证据(README 行号)

> L72: Turn messy, real-world HTML into clean Markdown — from the language you already work in.
> L76: Feed html-to-markdown the HTML you actually have — unclosed tags, CDATA, custom elements, broken entities, nested t
> L84: |**16 languages, one Rust core**|Rust, Python, Node.js, WASM, Java, Go, C#, PHP, Ruby, Elixir, R, Dart, Kotlin (And
> L339: - Xberg — the open-source content-intelligence engine: text, tables, and metadata from 101 formats (115 file exten

## 星数曲线

```mermaid
xychart-beta
    title "xberg-io/html-to-markdown 星数(近 13 点)"
    x-axis ["2026-12-02", "2026-12-03", "2026-12-05", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-24", "2026-12-31", "2027-01-01"]
    y-axis "stars" 890 --> 909
    line [891, 894, 896, 898, 899, 900, 901, 902, 905, 906, 907, 908, 908]
```

2026-12-02 891 → 2027-01-01 908（+17）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-31 · 置信度 high · 依据 README sha `762a739d9840` · [字段定义](../../DATASET.md)*
