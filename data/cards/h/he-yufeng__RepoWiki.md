# he-yufeng/RepoWiki

⭐ 326 · Python · MIT · 推送 2026-12-22 · [GitHub](https://github.com/he-yufeng/RepoWiki) · [官网](https://pypi.org/project/repowiki/) · 个人维护 · 中文 README

**为任意代码库生成 wiki 文档的开源终端/浏览器工具**

以 pip 包形式发布的代码库文档生成器：扫描仓库后产出结构化 wiki（项目概览、模块文档、Mermaid 架构图、PageRank 阅读路径），并附带一组不调用 LLM 的静态分析子命令（调用图、循环导入、死代码候选、影响测试映射、热点排序等）。支持 Markdown/JSON/HTML 三种导出与 docsify 静态站点发布，可本地扫描（尊重 .gitignore 与密钥文件跳过），带 SQLite 内容键控缓存实现增量重扫。需要用户提供 LLM API key（DeepSeek/OpenAI/Anthropic 等）。对比表中定位为可本地运行、带 CLI 的 DeepWiki 替代实现。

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

- pip 安装，支持本地仓库扫描与 Markdown/JSON/HTML 三种导出
- PageRank 阅读路径、符号索引、测试映射与死代码候选等静态分析子命令
- SQLite 内容键控缓存，未变更页面跳过重新生成与 LLM 调用
- 默认跳过 .env、SSH 私钥等常见敏感文件

## 适用场景

- 为新接手的代码库生成入门 wiki 与阅读路径
- 在 CI 中运行 testmap/dead-code 等检查并按退出码拦截
- 评审 diff 时按重要性排序确定阅读顺序

## 场景标签

`AI 写作` · 领域:内容生成

## 证据(README 行号)

> L10: **Open-source DeepWiki alternative** — generate comprehensive wiki documentation for any codebase from your termina
> L40: - **Structured wiki** — project overview, per-module docs, auto-detected architecture with Mermaid diagrams, and a 
> L57: - **Incremental re-runs**: the output directory keeps a `.repowiki-state.json` mapping each page to the inputs that

## 星数曲线

```mermaid
xychart-beta
    title "he-yufeng/RepoWiki 星数(近 16 点)"
    x-axis ["2026-11-24", "2026-11-26", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-15", "2026-12-16", "2026-12-18", "2026-12-22", "2026-12-23"]
    y-axis "stars" 309 --> 327
    line [310, 312, 314, 315, 318, 319, 318, 319, 320, 321, 322, 323, 325, 324, 325, 326]
```

2026-11-24 310 → 2026-12-23 326（+16）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-22 · 置信度 mid · 依据 README sha `ee195ec12c0d` · [字段定义](../../DATASET.md)*
