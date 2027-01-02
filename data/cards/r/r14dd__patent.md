# r14dd/patent

⭐ 570 · Rust · Apache-2.0 · 推送 2026-12-29 · [GitHub](https://github.com/r14dd/patent) · [官网](https://crates.io/crates/patent) · 个人维护

**给开发者查重代码工具创意的 CLI：判断是否已有同类实现**

Rust 编写的命令行工具，输入一段自然语言描述的开发工具创意，并行检索 19 个来源（crates.io、npm、PyPI、Homebrew、GitHub、Hacker News 等），用 fastembed 在本地嵌入并按余弦相似度排序，再由 LLM 将结果归纳为 Open/Crowded/Saturated 三级判定，判定以相似度数据为下限、且限定于实际检索到的来源。默认经本地 Ollama 出判定，`--fast` 可跳过 LLM。提供 TUI、JSON/Markdown 输出、库 crate 形式，并可作为 Claude Code 插件或 agent skill 安装。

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
- fastembed 本地嵌入、余弦相似度排序，匹配保留最近更新时间并标记 2 年以上未维护项
- LLM 判定三级（Open/Crowded/Saturated），并可用 --fast 仅凭相似度得出
- 退出码 0/1/2 对应判定，可用于脚本与 CI 门控

## 适用场景

- 动手开发前检查我的工具创意是否已有现成实现
- 在 CI 里用退出码拦截与现有工具重复的构建
- 让编码 agent 在写新工具前先搜索最接近的已有项目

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
    x-axis ["2026-12-04", "2026-12-05", "2026-12-10", "2026-12-15", "2026-12-18", "2026-12-30", "2027-01-02"]
    y-axis "stars" 569 --> 573
    line [570, 571, 570, 571, 572, 570, 570]
```

2026-12-04 570 → 2027-01-02 570（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-30 · 置信度 mid · 依据 README sha `e15a5cddbc10` · [字段定义](../../DATASET.md)*
