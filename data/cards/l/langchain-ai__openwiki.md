# langchain-ai/openwiki

⭐ 18,463 · TypeScript · MIT · 推送 2026-12-24 · [GitHub](https://github.com/langchain-ai/openwiki) · 组织维护

**为代码库生成并维护 agent 可用 wiki 文档的 CLI**

OpenWiki 将代码库与知识源转换为相互链接的 Markdown wiki：由用户已有的编码 agent 研究仓库并逐页撰写，OpenWiki 负责持久化任务队列、Claims 证据校验、源漂移处理与确定性收尾，事实可回溯到源证据以便增量更新。通过 `openwiki link` 将多个仓库组成可跨库搜索的 workspace，检索工具（search/read/list）为本地只读且不调用模型，另提供本地节点图可视化与静态导出。需要 Node.js 22.22+，生成能力依赖所接入的编码 agent 会话，无独立模型提供方配置。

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

- 接入 10 种编码 agent（Codex/Claude Code/Cursor 等），复用其已认证的模型会话
- Claims 源证据追踪与版本化，更新只关注变化部分
- 多仓库 workspace 链接与跨库检索，MCP 生命周期工具集
- 交互式节点图可视化，可导出静态站点发布

## 适用场景

- 让编码 agent 快速理解陌生仓库并回答代码问题
- 为跨多个仓库的服务建立统一可搜索的文档工作区
- 用 CI 定时任务在代码变更后自动更新文档 PR

## 场景标签

`AI 写作` · 领域:内容生成

## 证据(README 行号)

> L13: OpenWiki turns your codebase and knowledge sources into a linked Markdown wiki that you own. Your coding agent can 
> L30: The easiest way to get started is inside the coding agent you already use. OpenWiki uses that agent's authenticated
> L102: The coding agent investigates the repository, plans the wiki, and writes each assigned page sequentially with its 

## 星数曲线

```mermaid
xychart-beta
    title "langchain-ai/openwiki 星数(近 27 点)"
    x-axis ["2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24"]
    y-axis "stars" 18060 --> 18489
    line [18095, 18121, 18141, 18150, 18157, 18168, 18194, 18225, 18240, 18258, 18270, 18274, 18287, 18309, 18329, 18341, 18346, 18355, 18376, 18391, 18397, 18408, 18416, 18422, 18429, 18438, 18454]
```

2026-11-25 18,095 → 2026-12-24 18,454（+359）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-22 · 置信度 mid · 依据 README sha `bebab87e414b` · [字段定义](../../DATASET.md)*
