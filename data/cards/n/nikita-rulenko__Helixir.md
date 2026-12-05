# nikita-rulenko/Helixir

⭐ 91 · Rust · MIT · 推送 2026-12-02 · [GitHub](https://github.com/nikita-rulenko/Helixir) · 个人维护

**为 AI agent 提供跨 harness 的持久化记忆控制平面**

基于 HelixDB 的类型化知识图谱记忆系统：把 agent 输入拆为原子事实并按八种固定类型分类，写入时执行抽取与关系推断，读取时融合向量、BM25、图遍历与 Personalized PageRank，读取路径不调用生成式 LLM。通过 MCP 网关为 Codex、Claude Code、Cursor 等客户端提供单一共享记忆，附带 HelixDB RBAC 权限治理、事件时间窗口查询（flashbacks）与管理控制面。提供完整主机版与仅客户端两个安装包，支持 macOS/Linux 的 brew 与 apt 安装。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 写入时抽取与关系推断，读取路径不做生成式 LLM 调用
- 混合检索：向量 + BM25 + 图遍历 + Personalized PageRank
- 八种固定类型的原子事实本体与 SUPERSEDE/CONTRADICT 等写入决策
- 基于 HelixDB 的 RBAC 治理与事件时间窗口 flashback 查询

## 适用场景

- 让多个 agent 客户端共享同一份持久推理记忆
- 团队场景下按 RBAC 控制不同 agent 的记忆可见范围
- 按时间段查询记忆同时保留图上的因果关联上下文

## 场景标签

`知识图谱` `Agent 记忆` · 领域:Agent 开发

## 证据(README 行号)

> L5:  A governed, cross-harness memory control plane for AI agents.
> L51: For Codex, Claude Code, and Cursor, use one managed MCP gateway per host instead
> L170: |A cross-harness memory data plane and governance control plane|A replacement for the agent's execution loop, tool

## 星数曲线

```mermaid
xychart-beta
    title "nikita-rulenko/Helixir 星数(近 4 点)"
    x-axis ["2026-11-02", "2026-11-06", "2026-11-08", "2026-12-05"]
    y-axis "stars" 87 --> 92
    line [89, 88, 91, 91]
```

2026-11-02 89 → 2026-12-05 91（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-05 · 置信度 high · 依据 README sha `5a52a1b1f1e4` · [字段定义](../../DATASET.md)*
