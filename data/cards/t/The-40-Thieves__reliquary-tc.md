# The-40-Thieves/reliquary-tc

⭐ 20 · TypeScript · Apache-2.0 · 推送 2026-12-26 · [GitHub](https://github.com/The-40-Thieves/reliquary-tc) · [官网](https://docs.the40thieves.dev/reliquary-tc) · 组织维护

**面向 Obsidian 笔记库的受治理 MCP 服务器**

reliquary-tc 是一个为 Obsidian vault 提供治理化访问的 Model Context Protocol 服务器，供人与 agent 使用。所有工具调用经过统一管道：认证（OIDC/JWT/内置 OAuth 2.1 + passkey）、文件夹 ACL、只读开关、破坏性操作的人机确认和审计日志。在治理层之上提供全文/向量/图融合检索与情节记忆层（含衰减与遗忘），记忆存储于 vault 内并受同一 ACL 约束。默认只暴露五个工具的发现门面（3 元工具 + search/fetch），stdio 与 HTTP 两种传输；npm/Docker/.mcpb/独立二进制分发。README 自述为较重的方案，并在对比表中列出替代项目。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 186 个工具经统一治理管道：认证、ACL、只读开关、HITL 确认、审计日志
- 全文/向量/图融合检索与 vault 内情节记忆（衰减、遗忘）
- 默认五工具发现门面，可选 profile: core 精简暴露
- stdio + HTTP 传输，npm/Docker/.mcpb/独立二进制分发

## 适用场景

- 让 agent 在认证与 ACL 约束下读写 Obsidian 笔记库
- 为 AI 助手搭建带审计的笔记库 RAG 检索
- 需要人机确认与只读开关的安全场景接入 MCP

## 场景标签

`RAG` `语义搜索` `Agent 记忆` · 领域:Agent 开发

## 证据(README 行号)

> L23: reliquary-tc is a governed, agent-ready Model Context Protocol
> L26: ACLs, a read-only kill switch, HITL confirmation on destructive ops, and an audit log. It also

## 星数曲线

```mermaid
xychart-beta
    title "The-40-Thieves/reliquary-tc 星数(近 6 点)"
    x-axis ["2026-11-30", "2026-12-02", "2026-12-03", "2026-12-12", "2026-12-26", "2026-12-27"]
    y-axis "stars" 14 --> 21
    line [15, 17, 18, 19, 20, 20]
```

2026-11-30 15 → 2026-12-27 20（+5）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-21 · 置信度 high · 依据 README sha `01eaf795433e` · [字段定义](../../DATASET.md)*
