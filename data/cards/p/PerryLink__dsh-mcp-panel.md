# PerryLink/dsh-mcp-panel

⭐ 103 · JavaScript · Apache-2.0 · 推送 2026-12-31 · [GitHub](https://github.com/PerryLink/dsh-mcp-panel) · [官网](https://www.npmjs.com/package/dsh-mcp-panel) · 个人维护 · 中文 README

**DeepSeek Harness 用户的 MCP 服务器管理控制台插件**

以 dsh 插件形式为 DeepSeek Harness 提供 MCP 服务器管理面：/mcp 命令输出各服务器实时状态、健康诊断与自愈建议，Web UI 提供 Settings 驱动的服务器增删改、OAuth 授权、Resources 浏览与隔离工具试用台。写入默认关闭并强制审批，保留备份与回滚；工具试用经官方 ctx.tools.execute() 管线，结果不进入模型上下文。需 DSH >=0.3.0 与 Node ^24.22.3||>=26.13.1。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `None` |  |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- /mcp 命令面：实时状态、健康诊断、连通性探测与隔离工具试用
- Settings CRUD 双通道写入：revision 冲突检测、备份与回滚
- 写入默认关闭，运行中 agent 时强制审批并脱敏凭据
- 支持 MCP Apps（SEP-1865）能力探测与 11 语输出

## 适用场景

- 多 MCP 服务器场景下统一查看连接状态与健康诊断
- 在 Web UI 中增删改 MCP 服务器配置并管理 OAuth 授权
- 试用 MCP 工具而不污染模型上下文

## 场景标签

 · 领域:LLM 基础设施/MCP 管理工具

## 证据(README 行号)

> L3: **面向 DeepSeek Harness 的 MCP 管理控制台：实时状态观测、Settings 驱动的服务器 CRUD、OAuth 授权与隔离工具试用台**
> L15: 直接手改 `cordis.yml` 维护多个 MCP 服务器不仅容易写错缩进和密钥，还缺乏实时连接状态与健康诊断，每次测试工具又容易污染模型上下文。`dsh-mcp-panel` 构建在官方 `@deepseek-ai/dsh-m

## 星数曲线

```mermaid
xychart-beta
    title "PerryLink/dsh-mcp-panel 星数(近 9 点)"
    x-axis ["2026-12-03", "2026-12-05", "2026-12-10", "2026-12-12", "2026-12-15", "2026-12-18", "2026-12-23", "2026-12-28", "2027-01-02"]
    y-axis "stars" 99 --> 104
    line [101, 100, 101, 100, 101, 100, 102, 103, 103]
```

2026-12-03 101 → 2027-01-02 103（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-01 · 置信度 high · 依据 README sha `91e0f55d93d7` · [字段定义](../../DATASET.md)*
