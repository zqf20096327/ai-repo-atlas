# r14dd/patent

⭐ 570 · Rust · Apache-2.0 · 推送 2026-11-28 · [GitHub](https://github.com/r14dd/patent) · [官网](https://crates.io/crates/patent) · 个人维护

**开发者查新工具：检索包注册表判断你的工具想法是否已被实现**

面向准备动手开发新工具的开发者：输入一段自然语言描述，工具并发查询 crates.io、npm、PyPI、Homebrew、GitHub、Hacker News 等 19 个来源，本地用 fastembed 生成嵌入并按余弦相似度排序，再由 LLM（默认本地 Ollama 的 qwen3.5）给出 Open/Crowded/Saturated 三档结论，结论下限受相似度数据约束。支持 --fast 跳过 LLM、--json/--markdown 输出、TUI 交互与退出码供 CI 判定，也可作为 Rust 库复用。README 明确结论只覆盖已检索来源。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 一次查询并发检索 19 个来源（包注册表 + GitHub + Hacker News）
- 本地 fastembed 嵌入 + 余弦相似度排序，非关键词匹配
- LLM 归纳三档结论（Open/Crowded/Saturated），可 --fast 跳过 LLM
- 退出码 0/1/2 映射结论，可接入脚本与 CI

## 适用场景

- 动手写新 CLI 工具前查证是否已有同类实现
- 把查新作为 CI 门禁，脚本化判定空间拥挤程度
- 查看同类项目最后更新时间与维护状态

## 场景标签

`语义搜索` · 领域:知识与检索

## 证据(README 行号)

> L12: `patent` takes a plain-English dev-tool idea and searches 19 sources — package registries (crates.io, npm, PyPI, Ho
> L25: 2. **Semantic ranking** — every match is embedded locally with `fastembed` and ranked by cosine similarity to your 
> L27: 4. **Verdict** — an LLM summarises the landscape into one of three levels, *floored* against the similarity data so

## 星数曲线

```mermaid
xychart-beta
    title "r14dd/patent 星数(近 15 点)"
    x-axis ["2026-10-28", "2026-10-30", "2026-10-31", "2026-11-06", "2026-11-08", "2026-11-10", "2026-11-12", "2026-11-13", "2026-11-15", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-27", "2026-11-29", "2026-11-30"]
    y-axis "stars" 552 --> 571
    line [557, 558, 559, 553, 562, 565, 567, 566, 567, 566, 567, 568, 569, 570, 570]
```

2026-10-28 557 → 2026-11-30 570（+13）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-29 · 置信度 mid · 依据 README sha `78d246a4f930` · [字段定义](../../DATASET.md)*
