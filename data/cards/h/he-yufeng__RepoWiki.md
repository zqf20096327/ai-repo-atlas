# he-yufeng/RepoWiki

⭐ 328 · Python · MIT · 推送 2026-12-25 · [GitHub](https://github.com/he-yufeng/RepoWiki) · [官网](https://pypi.org/project/repowiki/) · 个人维护 · 中文 README

**为任意代码库生成 wiki 文档的开源 CLI/Web 工具**

以 pip 安装的代码库文档生成工具，可从终端或浏览器对仓库生成结构化 wiki：项目总览、逐模块文档、自动架构检测（Mermaid 图）与基于 PageRank 的阅读路径。生成需配置 LLM API key；静态分析部分（调用图、死代码候选、循环导入、模块耦合、符号索引、测试映射）确定性执行、零 LLM 调用。结果可导出 Markdown/JSON/HTML，支持终端问答 chat 命令，仅需 Python + SQLite，本地仓库可用。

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

- 结构化 wiki：总览、模块文档、Mermaid 架构图、PageRank 阅读路径
- 确定性静态分析：调用图、死代码/死模块/未用依赖候选、循环导入、模块耦合
- 导出 Markdown/JSON/HTML，支持 repowiki chat 终端问答
- 扫描尊重 .gitignore 并默认跳过常见密钥文件

## 适用场景

- 为自己的仓库生成可托管的 wiki 文档
- 接入 CI 用 --check 退出码检查死代码、未用导入等
- 离线检索符号、查询静态调用者/被调用者

## 场景标签

 · 领域:开发者工具/文档生成

## 证据(README 行号)

> L1: RepoWiki — generate wiki docs for any codebase
> L10: **Open-source DeepWiki alternative** — generate comprehensive wiki documentation for any codebase from your termina
> L30: pip install repowiki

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
*卡片 v1 · prompt 1.4 · 生成 2026-12-25 · 置信度 mid · 依据 README sha `96370139388e` · [字段定义](../../DATASET.md)*
