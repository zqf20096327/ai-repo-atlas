# langchain-ai/openwiki

⭐ 18,391 · TypeScript · MIT · 推送 2026-12-16 · [GitHub](https://github.com/langchain-ai/openwiki) · 组织维护

**为代码库生成并持续维护 Agent 可读文档的 CLI**

OpenWiki 将代码库与知识源转换为相互链接的 Markdown wiki，供编码 Agent 检索上下文、回答问题，人也可阅读或以交互图浏览。机制上：在既有编码 Agent（Codex、Claude Code 等）内运行，复用其已认证的模型会话，无需单独配置模型提供方；OpenWiki 负责任务队列、Claims 证据校验与持久化、来源漂移处理和最终产出。支持多仓库工作区搜索、MCP 检索工具、可视化图谱、可恢复更新与 CI 定时文档 PR。限制：宿主驱动运行目前仅支持代码 wiki，不支持个人知识库；Windows 下用 bun 安装可能需编译原生依赖。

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

- 追踪事实到源证据（Claims），更新时只聚焦变更部分
- 复用宿主编码 Agent 的模型会话，无需单独配置模型提供方
- openwiki link 将多仓库 wiki 组成工作区并跨库搜索
- GitHub Actions/GitLab CI/Bitbucket 定时生成文档 PR

## 适用场景

- 让编码 Agent 快速理解陌生仓库的上下文
- 为跨多仓库的服务维护统一的文档工作区
- 通过 CI 定时任务保持文档与代码同步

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
    x-axis ["2026-11-17", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16"]
    y-axis "stars" 17936 --> 18416
    line [17976, 17994, 18017, 18027, 18043, 18046, 18075, 18095, 18121, 18141, 18150, 18157, 18168, 18194, 18225, 18240, 18258, 18270, 18274, 18287, 18309, 18329, 18341, 18346, 18355, 18376]
```

2026-11-17 17,976 → 2026-12-16 18,376（+400）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-16 · 置信度 high · 依据 README sha `c5a25692dcd2` · [字段定义](../../DATASET.md)*
