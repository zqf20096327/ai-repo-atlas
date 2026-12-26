# liliang-cn/cortexdb

⭐ 557 · Go · MIT · 推送 2026-12-26 · [GitHub](https://github.com/liliang-cn/cortexdb) · [官网](https://liliang-cn.github.io/cortexdb/) · 个人维护 · 中文 README

**给编码 agent 共享的本地记忆库：知识图谱+SQLite 单文件**

为 Claude Code、Codex 等编码 agent 提供跨机器、跨会话的共享记忆：偏好、决策与项目事实在会话中自动捕获，并在下一次提问前召回；记忆与 git 文件关联，文件变更时标记过期。数据存于单个 SQLite 文件，内置知识图谱（SPARQL/Cypher/本体/推理），默认按词匹配无需模型，可选纯 Go 进程内嵌入模型做向量+关键词融合。通过 MCP server（20 个常用工具裁剪自约 180 个）暴露，另有 CLI、gRPC server 与 Go/Rust/Python/Node 客户端；服务不可达时本地排队、恢复后按序回传。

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

## 能力要点

- 多 agent 共享一个记忆源，支持离线 outbox 队列与恢复回传
- 知识图谱支持 SPARQL/Cypher、本体约束与历史查询
- 无模型时按词搜索，可选纯 Go 进程内嵌入模型，无需 API key
- MCP 工具从约 180 个裁剪至 20 个以降低 token 占用，附实时图谱 Web 视图

## 适用场景

- 让 Claude Code 与 Codex 等多个编码 agent 共享项目偏好与决策记录
- 跨多台机器同步 agent 会话记忆
- 在无网络/无 API key 环境下给 agent 提供本地记忆与检索

## 场景标签

`Agent 记忆` `知识图谱` · 领域:Agent 开发

## 证据(README 行号)

> L5: Memory your coding agents share. Tell Claude Code something once, and Codex, your other machines and next week's ses
> L63: - **One brain, many agents — even offline.** Point every agent and machine at one `cortexdb-grpc` server. If the se
> L64: - **Small tool footprint.** `cortexdb serve` lists 20 everyday MCP tools instead of ~180 (~45k tokens); `find_tools

## 星数曲线

```mermaid
xychart-beta
    title "liliang-cn/cortexdb 星数(近 17 点)"
    x-axis ["2026-11-27", "2026-11-28", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-07", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-21", "2026-12-23", "2026-12-25", "2026-12-26"]
    y-axis "stars" 530 --> 557
    line [532, 533, 534, 536, 538, 539, 541, 545, 547, 548, 549, 550, 551, 552, 553, 555, 555]
```

2026-11-27 532 → 2026-12-26 555（+23）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 high · 依据 README sha `22218d80c9e4` · [字段定义](../../DATASET.md)*
