# OriginTrail/dkg

⭐ 144 · TypeScript · Apache-2.0 · 推送 2026-12-31 · [GitHub](https://github.com/OriginTrail/dkg) · [官网](https://origintrail.io) · 组织维护

**给 AI agent 提供可共享、可验证的知识图谱记忆的节点软件**

OriginTrail DKG 以 Edge Node 形式为 agent 提供跨会话的知识图谱记忆：通过 npm 安装 CLI 并执行 mcp setup 即可接入 Claude Code、Codex、Cursor 等 MCP 客户端。知识按 Context Graph 与 Knowledge Asset 组织，分 Working Memory（本地草稿）、Shared Working Memory（同伴共享）、Verifiable Memory（链上承诺）三层。还提供 HTTP API、TypeScript SDK、Graph Computer Program 开发者预览与 NeuroSymbolic Marketplace（可在 testnet/Base/Gnosis 上买卖推理等服务，默认关闭）。发布上链需资金，Core Node 需注册与资金。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 通过 dkg mcp setup 一条命令接入 MCP 客户端
- Working/Shared/Verifiable 三层记忆，支持链上承诺验证
- 提供 HTTP API、TypeScript SDK、CLI、dashboard 与节点 UI
- NeuroSymbolic Marketplace 支持 agent 间买卖 AI 推理服务

## 适用场景

- 让 agent 在新会话中找回此前保存的带出处事实
- 多个 agent 共享同一项目知识图谱并互查结果
- 发布可验证的知识记录供第三方核对出处

## 场景标签

`Agent 记忆` `知识图谱` · 领域:Agent 开发

## 证据(README 行号)

> L11: You need Node.js 22.24.0+, 24.24.0+ or 26.15.0+ and npm 10 or later, on macOS, Linux or Windows. For Claude Code, C
> L29: A **Context Graph** groups knowledge for a project and defines who can access it. A **Knowledge Asset** groups rela
> L42: - **Run a Graph Computer Program.** Try the developer preview to approve a version, limit its permissions, and insp

## 星数曲线

```mermaid
xychart-beta
    title "OriginTrail/dkg 星数(近 7 点)"
    x-axis ["2026-11-25", "2026-12-02", "2026-12-13", "2026-12-18", "2026-12-31", "2027-01-01", "2027-01-02"]
    y-axis "stars" 132 --> 145
    line [133, 134, 140, 141, 142, 144, 144]
```

2026-11-25 133 → 2027-01-02 144（+11）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 high · 依据 README sha `79210d7aeb08` · [字段定义](../../DATASET.md)*
