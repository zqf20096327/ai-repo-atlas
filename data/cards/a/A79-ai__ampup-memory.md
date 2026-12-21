# A79-ai/ampup-memory

⭐ 69 · Rust · Apache-2.0 · 推送 2026-12-20 · [GitHub](https://github.com/A79-ai/ampup-memory) · [官网](https://www.ampup.ai/) · 组织维护

**为 AI 编码代理提供可跨会话积累经验的记忆层**

用 Rust 编写的 agent 记忆服务器：从历史运行结果中学习"建议"（advice），在下次任务开始时通过 get_advice 交付给代理；笔记与对话被抽取为带来源引用和读取权限的事实，数据以 Apache Iceberg 表存储在自托管目录或本机。默认本地运行，可经 Claude Code 插件、MCP 或 Cursor/VS Code 接入，提供 Studio Web UI 查看事实、轨迹与技能演化。无模型时仍可存储与搜索，但不学习建议。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 从成功运行中学习建议并在任务开始时交付
- 每条事实引用来源并执行来源级读取权限
- 存储为 Apache Iceberg 表，数据留在自有桶或本机
- 提供 MCP 接口与 Studio Web UI（事实/轨迹/技能页面）

## 适用场景

- 让编码代理避免在会话中重复读取文件与重复犯错
- 为团队沉淀跨会话的操作经验与踩坑记录
- 在本地或自有对象存储上自托管代理记忆

## 场景标签

`Agent 记忆` · 领域:Agent 开发

## 证据(README 行号)

> L11: Your coding agent re-reads the same files and repeats the same mistakes, session after session. AmpUp Memory
> L54: - **Advice learned from outcomes.** Before each task, the agent asks for advice and gets one skill for that kind of
> L244: claude mcp add --transport http ampup-memory http://localhost:8080/mcp

## 星数曲线

```mermaid
xychart-beta
    title "A79-ai/ampup-memory 星数(近 14 点)"
    x-axis ["2026-11-26", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21"]
    y-axis "stars" 0 --> 75
    line [4, 8, 13, 28, 30, 38, 44, 48, 52, 53, 61, 67, 69, 69]
```

2026-11-26 4 → 2026-12-21 69（+65）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `d471ac22868a` · [字段定义](../../DATASET.md)*
