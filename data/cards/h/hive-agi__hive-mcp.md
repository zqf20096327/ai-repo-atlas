# hive-agi/hive-mcp

⭐ 31 · Clojure · NOASSERTION · 推送 2026-12-31 · [GitHub](https://github.com/hive-agi/hive-mcp) · [官网](https://hive-mcp.com) · 组织维护

**为 AI 编码助手提供跨会话记忆与多 Agent 协调的 MCP 服务器**

以 MCP 服务器形式运行于用户现有编码工具旁，提供项目级持久记忆（本地存储、语义检索、TTL 过期）、知识图谱、共享看板与多 Agent 文件声明机制；通过 catch up/wrap up 两个会话仪式实现上下文重建与固化。后端为 Clojure JVM 进程，客户端入口为 Babashka 实现的 bb-mcp；需 Java 21、Babashka、Clojure CLI，Chroma 与 LSP sidecar 经 Docker 启动。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | NOASSERTION |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 跨会话持久记忆：本地存储、本地嵌入模型语义检索、按条目 TTL 过期
- 知识图谱将记忆与任务以结构化边连接
- 多 Agent 协调：文件声明阻塞、共享看板、不同厂商 harness 混用
- 以 Agent Skills（SKILL.md）形式分发操作知识，兼容 Claude Code/Codex/Cursor 等

## 适用场景

- 多个 Agent/harness 共享同一项目时的决策与约定留存
- 新会话开场快速重建项目上下文，避免重复解释代码库
- 会话结束前把学习成果固化为记忆与看板任务
- 多 Agent 并行开发时用文件声明避免编辑冲突

## 场景标签

`Agent 记忆` `知识图谱` `多智能体` · 领域:Agent 开发

## 证据(README 行号)

> L10: MCP
> L51: hive-mcp does not replace Claude Code, Codex CLI or any other harness. You keep the one
> L99: A running hive is two processes. The **backend** is the hive-mcp JVM serving nREPL on

## 星数曲线

```mermaid
xychart-beta
    title "hive-agi/hive-mcp 星数(近 2 点)"
    x-axis ["2026-12-04", "2027-01-02"]
    y-axis "stars" 30 --> 32
    line [31, 31]
```

2026-12-04 31 → 2027-01-02 31（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-02 · 置信度 mid · 依据 README sha `c255a16628dd` · [字段定义](../../DATASET.md)*
