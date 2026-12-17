# langchain-ai/openwiki

⭐ 18,397 · TypeScript · MIT · 推送 2026-12-17 · [GitHub](https://github.com/langchain-ai/openwiki) · 组织维护

**为代码库生成并维护 Agent 可读 Markdown 维基的 CLI**

OpenWiki 将代码库与知识来源转换为带链接的 Markdown 维基，事实追踪到源证据（Claims），支持增量更新、断点续跑与来源漂移处理。通过集成编码 Agent（Codex、Claude Code、Cursor 等）驱动生成，复用 Agent 已认证的模型会话，无需单独配置模型提供方；检索工具本地、只读且不调用模型。提供独立 CLI、多仓库工作区链接搜索、交互式图可视化，以及 GitHub Actions/GitLab CI 等定时更新方案。限制：编码 Agent 集成模式暂不支持个人知识库与连接器来源（如 LangSmith）。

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

- 事实以版本化源证据（Claims）追踪，更新只聚焦变化内容
- 复用编码 Agent 的已认证模型会话，无需单独配置模型提供方
- openwiki link 将多仓库维基组为工作区并跨库检索
- openwiki visualize 生成交互式节点图，可导出静态发布

## 适用场景

- 让编码 Agent 快速理解陌生仓库并回答代码问题
- 跨多个相关仓库建立统一可检索的文档工作区
- 用 CI 定时任务自动生成文档 PR 保持维基与代码同步

## 场景标签

`知识库管理` · 领域:知识与检索

## 证据(README 行号)

> L13: OpenWiki turns your codebase and knowledge sources into a linked Markdown wiki that you own. Your coding agent can 
> L30: The easiest way to get started is inside the coding agent you already use. OpenWiki uses that agent's authenticated
> L94: The coding agent investigates the repository, plans the wiki, and writes each assigned page sequentially with its n

## 星数曲线

```mermaid
xychart-beta
    title "langchain-ai/openwiki 星数(近 26 点)"
    x-axis ["2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17"]
    y-axis "stars" 17955 --> 18430
    line [17994, 18017, 18027, 18043, 18046, 18075, 18095, 18121, 18141, 18150, 18157, 18168, 18194, 18225, 18240, 18258, 18270, 18274, 18287, 18309, 18329, 18341, 18346, 18355, 18376, 18391]
```

2026-11-18 17,994 → 2026-12-17 18,391（+397）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 high · 依据 README sha `df9a19d75765` · [字段定义](../../DATASET.md)*
