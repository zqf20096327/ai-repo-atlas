# intigraph/quipu

⭐ 23 · Rust · Apache-2.0 · 推送 2027-01-01 · [GitHub](https://github.com/intigraph/quipu) · [官网](https://intigraph.github.io/quipu/) · 组织维护

**为 AI agent 提供受治理的双时态知识图谱存储**

Quipu 是面向 AI agent 与运维者的受治理双时态知识存储，把事实、决策与工作历史保存在同一图中。核心机制包括追加式事实历史与任意事务时点回查、SPARQL 1.1 查询、shacl 特性下的写入校验与拒绝/建议规则、OWL 推理层（可返回 unknown 而非猜测）、来源记录与实体解析、带信任标签的命名图、ed25519 签名写入与访问控制，以及导入隔离区的经验证分享。以安装脚本部署，要求 Python 3.9+ 与 curl；可通过 CLI、HTTP 服务器、MCP、Rust 库、Python 客户端和 WebAssembly 使用，支持离线运行。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 双时态事实历史：追加写入、不覆盖，可按任意事务时点查询
- 治理写入：SHACL 形状校验、拒绝/建议规则、OWL 推理可回答 unknown
- 多入口运行：CLI、HTTP 服务器与图浏览器、MCP、Rust 库、Python、WASM，可离线
- 经验证分享：导入隔离、冲突时退出并保持 ROOT 不变

## 适用场景

- 为多个 agent 共享带出处的项目事实与决策，避免重复粘贴上下文
- 通过 SHACL 形状治理 agent 对知识库的写入
- 回查知识在任一历史时点的状态以做审计
- 通过 MCP 把知识图谱接入 Claude Code 等 agent 客户端

## 场景标签

`知识图谱` `Agent 记忆` · 领域:Agent 开发

## 证据(README 行号)

> L17: **Quipu is a governed, bitemporal knowledge store for AI agents and the
> L40: |**Runs where you are**|One store behind a CLI, an HTTP server with a graph explorer, an MCP server, a Rust library
> L124: For Claude Code, connect the local MCP server to your database:

## 星数曲线

```mermaid
xychart-beta
    title "intigraph/quipu 星数(近 5 点)"
    x-axis ["2026-12-04", "2026-12-05", "2026-12-12", "2026-12-30", "2027-01-02"]
    y-axis "stars" 19 --> 24
    line [20, 21, 22, 23, 23]
```

2026-12-04 20 → 2027-01-02 23（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 high · 依据 README sha `010c62f8caff` · [字段定义](../../DATASET.md)*
