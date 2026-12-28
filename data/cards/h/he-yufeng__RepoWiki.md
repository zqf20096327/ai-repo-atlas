# he-yufeng/RepoWiki

⭐ 329 · Python · MIT · 推送 2026-12-27 · [GitHub](https://github.com/he-yufeng/RepoWiki) · [官网](https://pypi.org/project/repowiki/) · 个人维护 · 中文 README

**给代码库生成 wiki 文档的开源命令行与 Web 工具**

面向开发者，从终端或浏览器为任意代码库生成结构化 wiki：项目总览、逐模块文档、Mermaid 架构图、基于 PageRank 的阅读路径，并支持 Markdown/JSON/HTML 导出。除生成外附带一组确定性静态分析命令（调用图、测试映射、死代码/未用导入/环境变量等候选清单），多数不需 LLM 调用。使用前需配置 LLM API key，扫描时遵循 .gitignore 并默认跳过本地密钥文件。依赖为 Python + SQLite。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- pip 安装后可扫描本地仓库生成带 Mermaid 图与 PageRank 阅读路径的结构化 wiki
- 一组确定性静态分析 CLI：callers/callpath/dataflow/testmap/dead-code 等，多条命令零 LLM 调用
- 支持导出 Markdown/JSON/HTML，提供 repowiki chat 终端问答与 Web UI
- 扫描遵循 .gitignore/.repowikiignore 并默认跳过 .env、SSH 私钥等本地密钥文件

## 适用场景

- 为团队代码库自动生成带阅读指引的项目文档站
- 在 CI 中用 --check 退出码检查死代码、未用导入与未声明环境变量
- 改动文件后查受影响的测试文件与静态调用路径
- 接手陌生仓库时先浏览其符号索引与测试映射

## 场景标签

`文档问答` · 领域:知识与检索

## 证据(README 行号)

> L10: **Open-source DeepWiki alternative** — generate comprehensive wiki documentation for any codebase from your termina
> L40: - **Structured wiki** — project overview, per-module docs, auto-detected architecture with Mermaid diagrams, and a 
> L57: - **Class data flow**: `repowiki dataflow` lists, for each project class, the functions that create it (constructor

## 星数曲线

```mermaid
xychart-beta
    title "he-yufeng/RepoWiki 星数(近 19 点)"
    x-axis ["2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-15", "2026-12-16", "2026-12-18", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-27", "2026-12-28"]
    y-axis "stars" 311 --> 330
    line [312, 314, 315, 318, 319, 318, 319, 320, 321, 322, 323, 325, 324, 325, 326, 327, 328, 329, 329]
```

2026-11-29 312 → 2026-12-28 329（+17）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 mid · 依据 README sha `97ed301d2d51` · [字段定义](../../DATASET.md)*
