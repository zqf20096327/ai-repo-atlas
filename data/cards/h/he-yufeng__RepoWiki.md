# he-yufeng/RepoWiki

⭐ 329 · Python · MIT · 推送 2026-12-26 · [GitHub](https://github.com/he-yufeng/RepoWiki) · [官网](https://pypi.org/project/repowiki/) · 个人维护

**为任意代码库生成 wiki 文档的终端/浏览器开源工具**

命令行与 Web 双形态的代码库文档生成器：扫描仓库后产出结构化 wiki（项目概览、模块文档、Mermaid 架构图、PageRank 阅读路径），并附带符号索引、测试映射、死代码/死模块/未用导入/未用依赖候选、环境变量清单、循环导入视图与静态调用图等确定性分析子命令。扫描遵守 .gitignore 并默认跳过常见密钥文件。通过 pip 安装，依赖 Python 与 SQLite，生成内容时需配置 LLM API key；多数静态分析子命令零 LLM 调用。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- pip 安装后扫描本地仓库并导出 Markdown/JSON/HTML wiki
- PageRank 引导阅读路径与跨页符号链接
- 确定性静态分析套件：callers/callees/callpath/dataflow/cycles 等子命令
- 各报告支持 --check 退出码以接入 CI

## 适用场景

- 给新接手的仓库快速生成结构化阅读文档
- 在 CI 中检查未用依赖、导出错误与相对导入问题
- 用调用图查询某个符号的调用方与被调方

## 场景标签

`AI 写作` `代码审查` · 领域:编码与开发

## 证据(README 行号)

> L10: **Open-source DeepWiki alternative** — generate comprehensive wiki documentation for any codebase from your termina
> L25: |Dependencies|N/A|Docker + PostgreSQL|**Python + SQLite**|
> L32: # set your API key (DeepSeek, OpenAI, Anthropic, etc.)

## 星数曲线

```mermaid
xychart-beta
    title "he-yufeng/RepoWiki 星数(近 18 点)"
    x-axis ["2026-11-27", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-15", "2026-12-16", "2026-12-18", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26"]
    y-axis "stars" 311 --> 329
    line [312, 314, 315, 318, 319, 318, 319, 320, 321, 322, 323, 325, 324, 325, 326, 327, 328, 328]
```

2026-11-27 312 → 2026-12-26 328（+16）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 mid · 依据 README sha `2e5c68d75056` · [字段定义](../../DATASET.md)*
