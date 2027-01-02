# PerryLink/dsh-mcp-panel

⭐ 103 · JavaScript · Apache-2.0 · 推送 2027-01-01 · [GitHub](https://github.com/PerryLink/dsh-mcp-panel) · [官网](https://www.npmjs.com/package/dsh-mcp-panel) · 个人维护 · 中文 README

**给 DeepSeek Harness 用户的 MCP 服务器管理控制台**

以 dsh 插件形式提供的 MCP 管理面板：通过 /mcp 命令与 Web UI 查看各 MCP 服务器实时连接状态、工具清单与健康诊断，提供 Settings 页签下的服务器增删改（写入默认关闭、审批门控、自动备份回滚）、OAuth 授权与隔离工具试用台（经官方 ctx.tools.execute() 管线，结果不进入模型上下文）。要求 Node ^24.22.3 || >=26.13.1 与特定版本 DSH，零原生依赖，Apache-2.0 协议，README 明确声明为社区插件、与 DeepSeek 官方无关。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `None` |  |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- /mcp 命令提供实时状态摘要、健康诊断与连通性探测
- 服务器 CRUD 默认写入关闭，带 revision 冲突检测与备份回滚
- 隔离工具试用台经官方管线触发宿主审批链，不污染模型上下文
- 支持 MCP Apps（SEP-1865）能力探测与凭据引用脱敏

## 适用场景

- 在不手改 cordis.yml 的情况下管理多个 MCP 服务器
- 排查 MCP 服务器连接失败并获取自愈建议
- 试用 MCP 工具而不影响正在进行的对话上下文

## 场景标签

 · 领域:开发者工具/MCP 管理

## 证据(README 行号)

> L3: **面向 DeepSeek Harness 的 MCP 管理控制台：实时状态观测、Settings 驱动的服务器 CRUD、OAuth 授权与隔离工具试用台**
> L24: 直接手改 `cordis.yml` 维护多个 MCP 服务器不仅容易写错缩进和密钥，还缺乏实时连接状态与健康诊断，每次测试工具又容易污染模型上下文。`dsh-mcp-panel` 构建在官方 `@deepseek-ai/dsh-m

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
*卡片 v1 · prompt 1.4 · 生成 2027-01-02 · 置信度 high · 依据 README sha `237a1c287c1f` · [字段定义](../../DATASET.md)*
