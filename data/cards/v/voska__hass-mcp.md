# voska/hass-mcp

⭐ 352 · Python · MIT · 推送 2027-01-01 · [GitHub](https://github.com/voska/hass-mcp) · 个人维护

**让 Claude 等 LLM 通过 MCP 查询与控制 Home Assistant 的服务器**

实现 Model Context Protocol 的服务器，作为 AI 助手与 Home Assistant 实例之间的桥梁：提供约 20 个工具，覆盖实体查询与控制、自动化配置与 trace 检查、Lovelace 仪表盘编辑、历史与统计读取、错误日志过滤、模板渲染与服务调用。支持 stdio 与 streamable HTTP 两种传输方式，可经 Docker 或 uv/uvx 运行；提供工具禁用开关与敏感值默认脱敏。运行需已配置长期访问令牌的 Home Assistant 实例；HTTP 模式需自行配置反向代理或 VPN 等防护。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 实体查询/控制、自动化 trace、历史与统计读取等约 20 个 MCP 工具
- 支持 stdio 与 streamable HTTP 传输，可由多客户端共享一个服务器
- 工具禁用开关（HASS_MCP_DISABLED_TOOLS）与敏感值默认脱敏
- HTTP 模式文档列出反向代理/VPN/仅本机绑定三种防护方式

## 适用场景

- 用自然语言查询和控制家里的灯、传感器与设备
- 让 AI 帮忙排查自动化为什么没触发
- 让 Claude 读取 Home Assistant 的历史数据与错误日志
- 多客户端场景下共享一个 HTTP MCP 服务器

## 场景标签

 · 领域:智能家居/LLM 集成

## 证据(README 行号)

> L5: A Model Context Protocol (MCP) server for Home Assistant integration with Claude and other LLMs.
> L13: Hass-MCP enables AI assistants like Claude to interact directly with your Home Assistant instance, allowing them to
> L139: For deployments that can't use stdio — running behind an MCP gateway, hosting on Smithery, sharing one server acro

## 星数曲线

```mermaid
xychart-beta
    title "voska/hass-mcp 星数(近 3 点)"
    x-axis ["2026-12-04", "2026-12-24", "2027-01-02"]
    y-axis "stars" 351 --> 354
    line [353, 352, 352]
```

2026-12-04 353 → 2027-01-02 352（-1）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-02 · 置信度 high · 依据 README sha `432b542aa486` · [字段定义](../../DATASET.md)*
