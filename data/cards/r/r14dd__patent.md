# r14dd/patent

⭐ 572 · Rust · Apache-2.0 · 推送 2026-12-26 · [GitHub](https://github.com/r14dd/patent) · [官网](https://crates.io/crates/patent) · 个人维护

**开发者查重工具：检索代码点子是否已有现成实现**

输入一段英文描述的开发工具点子，命令行同时检索 19 个来源（crates.io、npm、PyPI、Homebrew、Packagist、Hex 等包注册表，加 GitHub 与 Hacker News），用 fastembed 本地生成嵌入并按余弦相似度排序，再由 LLM 将结果归纳为 Open/Crowded/Saturated 三级结论，结论以相似度数据为下限。支持 TUI 交互、JSON/Markdown 输出、退出码供 CI 门禁，并提供可复用的 library crate。结论仅覆盖已检索来源，不能证明点子不存在先例。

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

- 一次查询扇出到 19 个来源（包注册表+GitHub+Hacker News）
- fastembed 本地嵌入 + 余弦相似度语义排序
- LLM 三级结论 floored 于相似度数据；--fast 可跳过 LLM 纯本地运行
- 退出码映射结论（0/1/2）可直接接入脚本与 CI

## 适用场景

- 动手开发新 CLI 工具前检查是否已有同类实现
- 让 coding agent 在生成代码前先搜索最接近的现成工具
- 在 CI 脚本里用退出码自动判断查重结果

## 场景标签

`语义搜索` · 领域:知识与检索

## 证据(README 行号)

> L12: `patent` takes a plain-English dev-tool idea and searches 19 sources — package registries (crates.io, npm, PyPI, Ho
> L25: 2. **Semantic ranking** — every match is embedded locally with `fastembed` and ranked by cosine similarity to your 
> L27: 4. **Verdict** — an LLM summarises the landscape into one of three levels, *floored* against the similarity data so

## 星数曲线

```mermaid
xychart-beta
    title "r14dd/patent 星数(近 7 点)"
    x-axis ["2026-11-27", "2026-11-29", "2026-12-05", "2026-12-10", "2026-12-15", "2026-12-18", "2026-12-26"]
    y-axis "stars" 568 --> 573
    line [569, 570, 571, 570, 571, 572, 572]
```

2026-11-27 569 → 2026-12-26 572（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 mid · 依据 README sha `fe5953091cbb` · [字段定义](../../DATASET.md)*
