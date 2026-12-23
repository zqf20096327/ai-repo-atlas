# ariffazil/arifOS

⭐ 54 · Python · AGPL-3.0 · 推送 2026-12-22 · [GitHub](https://github.com/ariffazil/arifOS) · [官网](https://arif-fazil.com) · 个人维护

**给 AI agent 加的治理内核：执行前按十三条规则裁决**

arifOS 是一个面向 AI agent 的宪法式治理内核，以 MCP 服务器形式运行：在动作执行前将提议对照十三条规定（F1–F13）评估，返回 SEAL/SABAR/HOLD/VOID 四种裁决，每次受治理动作在追加式账本 VAULT999 留下记录。设计上把理解、提议、裁决、执行、验证五种职责分离，agent 不得自行授权，人类保留最终否决权（F13）。公开 MCP 端点提供 9 个工具；作者自述部分环节尚未经独立验证。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `viral` | AGPL-3.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 执行前对照 13 条 constitutional floors 输出 SEAL/SABAR/HOLD/VOID 裁决
- 以 MCP 服务器形式运行，任何支持 MCP 的 agent 可接入（公开端点 9 个工具）
- VAULT999 追加式账本记录每次受治理动作
- 人类最终否决权由 F13 保护，agent 不可自行授权

## 适用场景

- 让 agent 在执行高风险操作前先经过权限裁决
- 为多 agent 协作系统建立职责边界与可审计记录
- 在 agent 工作流中强制不可逆操作需人工批准

## 场景标签

`Agent 框架` · 领域:Agent 开发

## 证据(README 行号)

> L43: arifOS is a constitution with a codebase attached. It is the judging kernel of the arifOS Federation: before a cons
> L55: arifOS runs as a Model Context Protocol (MCP) server, so any agent that speaks MCP can call it, whatever model or f

## 星数曲线

```mermaid
xychart-beta
    title "ariffazil/arifOS 星数(近 3 点)"
    x-axis ["2026-11-24", "2026-12-12", "2026-12-23"]
    y-axis "stars" 52 --> 55
    line [53, 54, 54]
```

2026-11-24 53 → 2026-12-23 54（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 high · 依据 README sha `c2749cb911ac` · [字段定义](../../DATASET.md)*
