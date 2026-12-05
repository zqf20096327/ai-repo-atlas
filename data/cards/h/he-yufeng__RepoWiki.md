# he-yufeng/RepoWiki

⭐ 318 · Python · MIT · 推送 2026-12-01 · [GitHub](https://github.com/he-yufeng/RepoWiki) · [官网](https://pypi.org/project/repowiki/) · 个人维护 · 中文 README

**从终端为任意代码库生成 wiki 文档的 CLI 工具**

以 Python 包形式分发的代码库文档生成工具：扫描目录树并解析导入图，用 PageRank 排序文件重要性，经 4 次结构化 LLM 调用生成含 Mermaid 架构图与阅读路径的 wiki，支持 Markdown/JSON/HTML 三种导出及 Docsify 静态站点发布。附带 terminal Q&A（行级来源引用）、trace/impact/cycles 等无 LLM 的静态分析命令，结果缓存于 SQLite 以支持增量重扫。面向需要理解陌生代码库的开发者，模型经 litellm 接入 100+ 提供商。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 扫描本地仓库生成含架构图与 PageRank 阅读路径的结构化 wiki
- trace/impact/cycles 等不调用 LLM 的静态导入分析命令
- 内容哈希 SQLite 缓存，增量重扫跳过未变更模块的 LLM 调用
- chat 命令的多轮问答，回答附带 file:start-end 行级来源

## 适用场景

- 接手陌生开源仓库时生成阅读向导
- 代码评审前用 diff 命令对变更文件按影响排序
- 在 CI 中检查循环导入并输出 JSON 报告
- 将生成的 wiki 发布到 GitHub Pages 供团队查阅

## 场景标签

 · 领域:开发者工具/代码文档

## 证据(README 行号)

> L10: **Open-source DeepWiki alternative** — generate comprehensive wiki documentation for any codebase from your termina
> L139: 3. **Analyze** — Send file tree + key files to LLM in 4 structured passes (overview, modules, architecture, readin
> L104: Detects Python, JavaScript, TypeScript, Go, Rust, Java, Kotlin, C/C++, C#, Ruby, PHP, Swift, and 30+ more. Any of 

## 星数曲线

```mermaid
xychart-beta
    title "he-yufeng/RepoWiki 星数(近 17 点)"
    x-axis ["2026-11-02", "2026-11-06", "2026-11-08", "2026-11-10", "2026-11-11", "2026-11-12", "2026-11-15", "2026-11-19", "2026-11-20", "2026-11-22", "2026-11-23", "2026-11-26", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05"]
    y-axis "stars" 296 --> 321
    line [300, 298, 301, 306, 305, 306, 307, 306, 307, 308, 310, 312, 314, 315, 318, 319, 318]
```

2026-11-02 300 → 2026-12-05 318（+18）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-30 · 置信度 mid · 依据 README sha `ef51cf357370` · [字段定义](../../DATASET.md)*
