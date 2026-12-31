# he-yufeng/RepoWiki

⭐ 330 · Python · MIT · 推送 2026-12-30 · [GitHub](https://github.com/he-yufeng/RepoWiki) · [官网](https://pypi.org/project/repowiki/) · 个人维护 · 中文 README

**为任意代码库生成 wiki 文档的开源 CLI/Web 工具**

以 `pip install repowiki` 安装的代码库文档生成工具：扫描目录树后做本地静态分析（导入图、PageRank 重要性排序、死代码/密钥/TODO 等审计），再将文件树与关键文件分 4 次结构化调用送入 LLM，生成项目概览、模块文档、架构图与阅读路径，结果缓存在 SQLite 并可导出为 Markdown/JSON/HTML 或 GitHub Pages。支持 `repowiki chat` 带行号引用的问答，可分析本地仓库，依赖 Python + SQLite。面向需要快速理解陌生代码库的开发者。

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

- 本地静态分析无需 LLM：导入图、PageRank 排序、死代码/密钥/异常处理等审计
- LLM 4 次结构化调用生成概览、模块文档、架构图与阅读路径
- grounded 问答带行号引用，支持 Markdown/JSON/HTML/GitHub Pages 导出
- SQLite 按内容哈希增量缓存，重新扫描跳过未变更文件

## 适用场景

- 接手陌生代码库时生成结构化 wiki 与阅读路径
- CI 中检查类型注解覆盖率、TODO 与硬编码密钥
- 用带行号引用的问答了解代码库细节
- 为团队生成可部署到 GitHub Pages 的项目文档

## 场景标签

 · 领域:开发者工具/代码文档

## 证据(README 行号)

> L10: **Open-source DeepWiki alternative** — generate comprehensive wiki documentation for any codebase from your termina
> L40: - **Structured wiki**: project overview, per-module docs, architecture diagrams, a PageRank reading path, cross-lin
> L90: 3. **Analyze** — Send file tree + key files to LLM in 4 structured passes (overview, modules, architecture, reading

## 星数曲线

```mermaid
xychart-beta
    title "he-yufeng/RepoWiki 星数(近 18 点)"
    x-axis ["2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-15", "2026-12-16", "2026-12-18", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-27", "2026-12-30", "2026-12-31"]
    y-axis "stars" 314 --> 331
    line [315, 318, 319, 318, 319, 320, 321, 322, 323, 325, 324, 325, 326, 327, 328, 329, 330, 330]
```

2026-12-02 315 → 2026-12-31 330（+15）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-31 · 置信度 mid · 依据 README sha `dd4901bac7c8` · [字段定义](../../DATASET.md)*
