# TyKolt/kremis

⭐ 16 · Rust · Apache-2.0 · 推送 2026-12-28 · [GitHub](https://github.com/TyKolt/kremis) · [官网](https://kremis.mintlify.app) · 个人维护

**为 AI 助手提供确定性知识图谱记忆层的 MCP 服务器**

用 Rust 编写的确定性图引擎，以单一二进制形式提供 CLI、HTTP API 与 MCP 三种接口。核心机制：所有节点均来自真实摄取信号，缺失数据返回显式 unknown 而非编造；查询结果带 grounding 字段（fact/inference/unknown）；/certify 端点输出绑定 BLAKE3 图状态哈希的可验证查询证书。持久化基于 redb 嵌入数据库的 ACID 事务。当前为 Alpha 阶段，v1.0 前可能存在破坏性变更。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 确定性输出：相同输入产生相同输出，核心无异步与浮点运算
- BLAKE3 图状态哈希与 KVQC 可验证查询证书（证明事实或其缺失）
- CLI + HTTP API + MCP 三接口指向同一引擎
- 提供虚构服务注册表上的反编造基准测试（含长上下文与模型写图场景）

## 适用场景

- 给 Claude、Cursor 等 MCP 客户端接入可验证的记忆层
- 对 LLM 生成的声明逐条对照图谱做事实核验
- 合规场景下导出确定性快照并验证数据完整性

## 场景标签

`知识图谱` `Agent 记忆` · 领域:Agent 开发

## 证据(README 行号)

> L5:  A deterministic knowledge graph MCP server. Local, single binary, no LLM in the loop.
> L37: - **CLI + HTTP API + MCP bridge** — Three interfaces to the same engine: terminal, REST, and AI assistants
> L48: Give Claude, Cursor, or any MCP-compatible assistant a verifiable memory layer. Kremis stores facts as graph nodes 

## 星数曲线

```mermaid
xychart-beta
    title "TyKolt/kremis 星数(近 2 点)"
    x-axis ["2026-12-04", "2027-01-02"]
    y-axis "stars" 15 --> 17
    line [16, 16]
```

2026-12-04 16 → 2027-01-02 16（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-29 · 置信度 high · 依据 README sha `4c20372c1ae0` · [字段定义](../../DATASET.md)*
