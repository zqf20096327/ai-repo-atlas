# he-yufeng/RepoWiki

⭐ 328 · Python · MIT · 推送 2026-12-24 · [GitHub](https://github.com/he-yufeng/RepoWiki) · [官网](https://pypi.org/project/repowiki/) · 个人维护 · 中文 README

**为任意代码库生成 wiki 文档的开源命令行工具（DeepWiki 替代）**

从终端或浏览器为任意代码库生成结构化 wiki 文档：项目总览、模块文档、Mermaid 架构图、PageRank 引导阅读路径。扫描时遵守 .gitignore 并默认跳过本地密钥文件。除 LLM 生成内容外，还提供大量确定性静态分析：符号索引、测试映射、死代码/死模块/未用导入候选、静态调用图、循环依赖、耦合度与圈复杂度报告，多数支持 JSON 输出与 CI 的 --check 退出码。通过 pip 安装，需配置 LLM API key，依赖 Python + SQLite，支持 Markdown/JSON/HTML 导出与 Web UI、终端问答。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- pip install 一条命令运行，支持本地仓库扫描，导出 Markdown/JSON/HTML
- PageRank 引导阅读路径与交叉链接的符号索引
- 确定性静态分析套件：调用图、测试映射、死代码/耦合度/复杂度，多项带 CI --check
- 终端问答 repowiki chat 与 Web UI，多份报告通过 API 端点提供

## 适用场景

- 为新接手的代码库生成带阅读路径的 wiki 文档
- 在 CI 中检查死代码候选与导出一致性
- 查询某符号的静态调用者/被调用者与调用路径
- 不 clone 远程仓库直接扫描 URL 生成文档

## 场景标签

`文档问答` `文档解析` `代码审查` · 领域:编码与开发

## 证据(README 行号)

> L10: **Open-source DeepWiki alternative** — generate comprehensive wiki documentation for any codebase from your termina
> L32: # set your API key (DeepSeek, OpenAI, Anthropic, etc.)
> L40: - **Structured wiki** — project overview, per-module docs, auto-detected architecture with Mermaid diagrams, and a 

## 星数曲线

```mermaid
xychart-beta
    title "he-yufeng/RepoWiki 星数(近 17 点)"
    x-axis ["2026-11-25", "2026-11-26", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-15", "2026-12-16", "2026-12-18", "2026-12-22", "2026-12-23", "2026-12-24"]
    y-axis "stars" 309 --> 328
    line [310, 312, 314, 315, 318, 319, 318, 319, 320, 321, 322, 323, 325, 324, 325, 326, 327]
```

2026-11-25 310 → 2026-12-24 327（+17）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-24 · 置信度 mid · 依据 README sha `083e779cedfd` · [字段定义](../../DATASET.md)*
