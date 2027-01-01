# Golden0Voyager/kimi-code-usage

⭐ 14 · Python · 推送 2026-12-15 · [GitHub](https://github.com/Golden0Voyager/kimi-code-usage) · 个人维护 · 中文 README

**为 Kimi Coding Plan 用户追踪 API 用量配额的工具链**

由三个组件组成的用量查询工具链：Rich 渲染的终端 CLI（支持 JSON/plain 输出）、向 MCP 兼容 Agent 暴露 get_kimi_usage 工具的 MCP Server、VS Code 状态栏扩展（可配置刷新间隔与低配额阈值）。前置条件是 Kimi Code 控制台创建的 sk-kimi-xxx 格式 API Key。可选开启月度会员用量抓取，需 WebBridge 与浏览器扩展配合；另支持读取本地 Codex 认证文件查询 ChatGPT Plus 用量。附 5 个月实际用量的成本分析数据。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `none` | — |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- CLI/MCP Server/VS Code 扩展三组件共享同一查询能力
- MCP Server 可接入 Claude Code、Cursor、Windsurf 等 MCP 兼容 Agent
- VS Code 状态栏显示周/5 小时配额，支持阈值告警与 pace 指示
- 附 5 个月约 3,152M tokens 的实际用量与成本对比数据

## 适用场景

- 在终端随时查看 Kimi Coding Plan 的周/5 小时配额
- 让 MCP Agent 直接回答我的 Kimi 配额还剩多少
- 在 VS Code 状态栏监控配额并在低额时变色提醒

## 场景标签

 · 领域:LLM 基础设施/用量监控

## 证据(README 行号)

> L21: In the era of "Vibecoding," transparency of resources is a prerequisite for flow. **Kimi Code Usage** is a meticulo
> L57: > Exposes `get_kimi_usage` to any MCP-compatible AI Agent.

## 星数曲线

```mermaid
xychart-beta
    title "Golden0Voyager/kimi-code-usage 星数(近 3 点)"
    x-axis ["2026-12-03", "2026-12-27", "2027-01-01"]
    y-axis "stars" 13 --> 16
    line [15, 14, 14]
```

2026-12-03 15 → 2027-01-01 14（-1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-29 · 置信度 high · 依据 README sha `3512f832e9c1` · [字段定义](../../DATASET.md)*
