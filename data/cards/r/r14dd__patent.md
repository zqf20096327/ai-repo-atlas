# r14dd/patent

⭐ 570 · Rust · Apache-2.0 · 推送 2026-12-29 · [GitHub](https://github.com/r14dd/patent) · [官网](https://crates.io/crates/patent) · 个人维护

**面向开发者的代码创意查重 CLI：检查开发工具是否已被实现**

一个 Rust 编写的命令行/TUI 工具，输入一段自然语言描述的开发工具想法，并发检索 crates.io、npm、PyPI、Homebrew、GitHub、Hacker News 等 19 个来源，用 fastembed 在本地嵌入并以余弦相似度排序，最后由 LLM 将结果归纳为 Open/Crowded/Saturated 三级结论，且结论被相似度数据下限约束。支持 --fast 跳过 LLM、--json/--markdown 输出、退出码供 CI 使用，另可作为库 crate 复用。默认本地 Ollama 生成结论，或经 OpenAI 兼容接口调用远端模型。需 glibc 2.38+。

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

- 一次查询并发检索 19 个来源，本地语义嵌入排序（fastembed + 余弦相似度）
- LLM 结论被相似度数据下限约束，明确声明只能证明存在、不能证明不存在
- 退出码映射三级结论，可用于脚本与 CI 门控
- 提供 find-existing 技能供编码 agent 先检索再动手

## 适用场景

- 动手开发前检查类似的开发工具是否已存在
- 在 CI 或脚本中按退出码判断某个工具赛道拥挤程度
- 让编码 agent 在生成代码前先运行查重检索

## 场景标签

`语义搜索` · 领域:知识与检索

## 证据(README 行号)

> L12: `patent` takes a plain-English dev-tool idea and searches 19 sources — package registries (crates.io, npm, PyPI, Ho
> L25: 2. **Semantic ranking** — every match is embedded locally with `fastembed` and ranked by cosine similarity to your 
> L27: 4. **Verdict** — an LLM summarises the landscape into one of three levels, *floored* against the similarity data so

## 星数曲线

```mermaid
xychart-beta
    title "r14dd/patent 星数(近 6 点)"
    x-axis ["2026-12-01", "2026-12-05", "2026-12-10", "2026-12-15", "2026-12-18", "2026-12-30"]
    y-axis "stars" 569 --> 573
    line [570, 571, 570, 571, 572, 570]
```

2026-12-01 570 → 2026-12-30 570（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-28 · 置信度 mid · 依据 README sha `9987a47c797f` · [字段定义](../../DATASET.md)*
