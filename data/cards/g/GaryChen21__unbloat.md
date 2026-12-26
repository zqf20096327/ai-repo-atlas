# GaryChen21/unbloat

⭐ 18 · Python · MIT · 推送 2026-12-25 · [GitHub](https://github.com/GaryChen21/unbloat) · 个人维护

**给 AI 编码 agent 的上下文压缩工具：无损折叠工具输出以减少输入 token**

Unbloat 以 Agent Skill、MCP server、透明折叠代理与 CLI 四种形态提供：将体积庞大的工具输出（日志、测试报告、diff、JSON）折叠成带行号锚点的摘要存入本地 vault，按需 unfold 精确恢复原文（SHA-256 一致），并内置 5 分钟 prompt cache 感知的 API 反向代理与 stdio MCP 代理。零必需依赖，Python 3.10+，经第三方审计修复多项问题。适用于使用 Claude Code、Cursor 等 agent 的开发者。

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

- 无损折叠：100% 声明推理/精度持平，unbloat restore 可恢复字节一致的原文
- MCP 透明代理可置于任意 stdio MCP 服务器前，折叠超阈值的 tools/call 响应
- cache-safe 反向代理区分缓存热/冷期，仅折叠新尾部工具结果
- 离线会话审计器扫描本地 JSONL 记录，定位 bloat bombs 与可节省 token

## 适用场景

- 编码 agent 会话中压缩测试/构建/日志输出以降低 token 成本
- 为任意 MCP 服务器输出统一加折叠层而不改动 host
- 离线审计 Claude Code 会话记录找出重放开销来源

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L12: **Unbloat** is a **zero-touch context firewall** and universal Agent Skill (`SKILL.md`), Model Context Protocol (`M
> L112: - **Transparent MCP Folding Proxy (`unbloat proxy -- <cmd>`):** Sits in front of *any* stdio MCP server (GitHub, S

## 星数曲线

```mermaid
xychart-beta
    title "GaryChen21/unbloat 星数(近 5 点)"
    x-axis ["2026-12-20", "2026-12-21", "2026-12-24", "2026-12-25", "2026-12-26"]
    y-axis "stars" 6 --> 19
    line [7, 10, 11, 18, 18]
```

2026-12-20 7 → 2026-12-26 18（+11）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 mid · 依据 README sha `f20411813723` · [字段定义](../../DATASET.md)*
