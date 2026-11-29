# he-yufeng/RepoWiki

⭐ 312 · Python · MIT · 推送 2026-11-28 · [GitHub](https://github.com/he-yufeng/RepoWiki) · [官网](https://pypi.org/project/repowiki/) · 个人维护 · 中文 README

**开源 DeepWiki 替代：为任意代码库生成 wiki 文档**

以 CLI 和 Web UI 形式运行的代码库文档生成工具：扫描目录树并过滤敏感文件，解析 Python/JS/TS 等语言的 import 关系后用 PageRank 排序文件重要性，分 4 个结构化 pass 调用 LLM 生成项目概览、模块文档、架构 Mermaid 图和 PageRank 阅读路径；输出 Markdown/JSON/HTML，支持 docsify 静态站点发布。增量重扫基于内容哈希的 SQLite 缓存跳过未变更模块；`trace`/`impact`/`diff` 为零 LLM 的静态分析；终端 chat 提供带行级出处的多轮问答，检索用内置 TF-IDF 索引。依赖 Python + SQLite，无需 Docker 或数据库服务。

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

- 扫描生成结构化 wiki：概览、模块文档、Mermaid 架构图、PageRank 阅读路径
- 增量重扫复用内容哈希缓存，未变更模块跳过 LLM 调用
- chat 问答每条回答附 file:start-end 行级出处
- trace/impact/diff 提供零 LLM 的 import 链与影响面静态分析

## 适用场景

- 接手陌生代码库时快速生成导读与模块文档
- 代码评审前按 diff 重要性排序决定阅读顺序
- 将 wiki 发布到 GitHub Pages 供团队浏览
- 在终端就本地仓库做多轮问答

## 场景标签

`文档问答` · 领域:知识与检索

## 证据(README 行号)

> L10: **Open-source DeepWiki alternative** — generate comprehensive wiki documentation for any codebase from your termina
> L118: 3. **Analyze** — Send file tree + key files to LLM in 4 structured passes (overview, modules, architecture, readin
> L53: - **Web viewer + terminal chat**: a three-column browser UI, or `repowiki chat .` for grounded Q&A in the terminal.

## 星数曲线

```mermaid
xychart-beta
    title "he-yufeng/RepoWiki 星数(近 17 点)"
    x-axis ["2026-10-27", "2026-10-28", "2026-10-31", "2026-11-01", "2026-11-02", "2026-11-06", "2026-11-08", "2026-11-10", "2026-11-11", "2026-11-12", "2026-11-15", "2026-11-19", "2026-11-20", "2026-11-22", "2026-11-23", "2026-11-26", "2026-11-29"]
    y-axis "stars" 297 --> 313
    line [300, 301, 300, 299, 300, 298, 301, 306, 305, 306, 307, 306, 307, 308, 310, 312, 312]
```

2026-10-27 300 → 2026-11-29 312（+12）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-29 · 置信度 mid · 依据 README sha `1531ffe959b9` · [字段定义](../../DATASET.md)*
