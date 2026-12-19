# langchain-ai/openwiki

⭐ 18,408 · TypeScript · MIT · 推送 2026-12-18 · [GitHub](https://github.com/langchain-ai/openwiki) · 组织维护

**给代码库生成并维护 agent 可读的链接式 Markdown wiki 的 CLI**

OpenWiki 把代码库与知识来源转成用户拥有的链接式 Markdown wiki，供编码 agent 检索上下文、回答问题，也可作为交互式图浏览。主要在已有编码 agent（Codex、Claude Code 等）内运行，复用其模型会话，无需单独配置模型提供方；也提供独立 CLI。通过 Claims 机制把事实追踪到源证据，支持中断续跑、多页并行生成、多仓库工作区搜索、MCP 检索工具与可视化导出。限制：host 驱动模式仅支持仓库 wiki，连接器来源（含 LangSmith）暂不支持，静态可视化页需联网加载 CDN。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 动量与使用信号

- 维护:`active` — 距上次 push 0.7 天,年发版 29,105 位贡献者
- 涨星:近 1 天 **+24**(自 20261016 起算)
- 安装:npm 包 `openwiki` 月下载 189,618
- 平台:— · 协议:OPENAI-API / MCP / OLLAMA

## 能力要点

- 以 Claims 溯源机制追踪 wiki 事实到源证据，支持断点续跑与页面级持久化
- openwiki link 把多仓库 wiki 组成工作区，agent 可跨仓库搜索与读取
- 提供本地只读、无模型调用的 MCP 检索工具（openwiki_search/openwiki_read）
- 支持 GitHub Actions/GitLab CI/Bitbucket Pipelines 定时更新并以 PR 交付

## 适用场景

- 让编码 agent 快速理解陌生仓库的架构与上下文
- 为跨多个仓库的服务维护统一可搜索的文档工作区
- 通过 CI 定时任务保持仓库文档与代码同步

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L13: OpenWiki turns your codebase and knowledge sources into a linked Markdown wiki that you own. Your coding agent can 
> L30: The easiest way to get started is inside the coding agent you already use. OpenWiki uses that agent's authenticated
> L94: The coding agent investigates the repository, plans the wiki, and writes each assigned page sequentially with its n

## 星数曲线

```mermaid
xychart-beta
    title "langchain-ai/openwiki 星数(近 26 点)"
    x-axis ["2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19"]
    y-axis "stars" 17989 --> 18446
    line [18027, 18043, 18046, 18075, 18095, 18121, 18141, 18150, 18157, 18168, 18194, 18225, 18240, 18258, 18270, 18274, 18287, 18309, 18329, 18341, 18346, 18355, 18376, 18391, 18397, 18408]
```

2026-11-20 18,027 → 2026-12-19 18,408（+381）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 high · 依据 README sha `daf395fcd670` · [字段定义](../../DATASET.md)*
