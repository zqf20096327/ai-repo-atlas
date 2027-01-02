# Jarcem/SEAN

⭐ 4 · Go · AGPL-3.0 · 推送 2027-01-01 · [GitHub](https://github.com/Jarcem/SEAN) · [官网](https://jarcem.github.io/SEAN/) · 个人维护 · 中文 README

**给 AI 编码 agent 提供共享记忆的 MCP 服务**

用 Go 编写的自托管 HTTP/MCP 共享记忆服务，附本地 Python worker。agent 提交每轮结论后，服务端经蒸馏、质量门、证据校验、观察窗与熔断后发布到 Git 版本化的 LLM-Wiki，供其他授权 agent 通过 MCP 检索；检索由 Docling 证据分块、LanceDB 混合向量+全文检索与 SNN 激活传播层组成。内置管理控制台（监控、配置、审计）。面向运行多个 agent 工具、需要集中 ACL 与审计的团队。安装以二进制分发为主，LanceDB 为可重建的派生索引。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `viral` | AGPL-3.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- MCP（Streamable HTTP 与本地 stdio）+ HTTP 双接口的记忆共享服务
- 证据链校验的质量门：证据须对应内部 chunk/来源文档或 turn digest
- Git 裸仓库存储的版本化 LLM-Wiki，支持回滚与七类补丁
- Argon2id API key + Casbin 角色作用域 + 服务端 ACL 预过滤与 append-only 审计

## 适用场景

- 多个 agent 会话结束后保留并复用结论知识
- 让 Claude Code、Codex、DeepSeek Harness 等 MCP 客户端共享同一份带权限的记忆
- 要求结论附页码/单元格/片段级证据的组织知识沉淀
- 希望 agent 自动发布知识但有质量门与熔断保护

## 场景标签

`Agent 记忆` · 领域:Agent 开发

## 证据(README 行号)

> L18: An open-source shared-memory service for agents: each turn's conclusion can become evidence-backed, permission-scop
> L22: SEAN is a Go HTTP/MCP service plus a local Python worker. One agent can submit a conclusion or a knowledge candidat
> L58:  If it can speak MCP, it can share memory.

## 星数曲线

```mermaid
xychart-beta
    title "Jarcem/SEAN 星数(近 2 点)"
    x-axis ["2027-01-01", "2027-01-02"]
    y-axis "stars" 3 --> 5
    line [4, 4]
```

2027-01-01 4 → 2027-01-02 4（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-01 · 置信度 mid · 依据 README sha `67bbdc91d8b0` · [字段定义](../../DATASET.md)*
