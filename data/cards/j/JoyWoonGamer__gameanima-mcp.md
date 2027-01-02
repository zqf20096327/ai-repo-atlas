# JoyWoonGamer/gameanima-mcp

⭐ 4 · JavaScript · NOASSERTION · 推送 2026-12-29 · [GitHub](https://github.com/JoyWoonGamer/gameanima-mcp) · [官网](https://gameanima.com/public/en/docs.html) · 组织维护 · 中文 README

**给游戏设计师与 AI agent 提供带出处的游戏设计决策知识 MCP 接入材料**

本仓库是 GameAnima（可验证的游戏设计决策层）的官方 MCP 接入材料库：通过远程 MCP 端点（gameanima.com/mcp）将用户的 AI 客户端接入 GameAnima 服务，提供带来源条目、证据分级与可复算数值的游戏设计诊断与方案。仓库仅提供接入配置、文档、示例调用日志与技能包安装说明，服务端与知识资产不开源、不提供自托管。接入需 GameAnima 账号的 MCP 权限，认证用 OAuth（PKCE）或个人 key，查询内容会发送到 GameAnima 服务器，非纯本地处理。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 每个结论携带来源条目、证据分级（A–E）与可核验摘录
- 数值附公式卡与变量表，可复算；证据不足时输出缺失事实清单而非编造
- 提供五个真实生产调用日志作为示例（含症状分诊、数值复算、规则权衡）
- 提供 Claude Code、Codex、opencode、Qoder、WorkBuddy、Hermes 的现成接入配置

## 适用场景

- 放置游戏次日留存下降时，让 agent 按症状分诊给出诊断路径
- 核对数值设计目标是否可达并复算调整方案
- 在免费获取与付费售卖的货币政策间做系统规则权衡时获取带证据的参考

## 场景标签

 · 领域:游戏开发/知识服务接入

## 证据(README 行号)

> L9: MCP (Model Context Protocol) is an open protocol that lets AI clients connect to external tools and knowledge in a s
> L34: Connect your own MCP client (Claude Code, Codex, Cursor, VS Code / Copilot, Hermes, opencode, Qoder, WorkBuddy, and
> L56: How it works: your MCP client → gameanima.com/mcp → tool set → dual-pool retrieval → sourced answers

## 星数曲线

```mermaid
xychart-beta
    title "JoyWoonGamer/gameanima-mcp 星数(近 2 点)"
    x-axis ["2026-12-12", "2027-01-02"]
    y-axis "stars" 3 --> 5
    line [4, 4]
```

2026-12-12 4 → 2027-01-02 4（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-11 · 置信度 high · 依据 README sha `b4efa14614f4` · [字段定义](../../DATASET.md)*
