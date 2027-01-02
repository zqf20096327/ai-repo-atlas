# homeassistant-ai/ha-mcp

⭐ 8,680 · Python · MIT · 推送 2026-12-31 · [GitHub](https://github.com/homeassistant-ai/ha-mcp) · [官网](https://homeassistant-ai.github.io/ha-mcp/) · 组织维护

**把 Home Assistant 接入 AI 助手的 MCP 服务器（85 个工具）**

HA-MCP 通过 MCP 协议将用户的 AI 助手连接到 Home Assistant，提供 85 个工具覆盖实体搜索、设备控制、自动化/脚本/仪表盘管理、历史监控、备份与安全策略（只读模式、工具审批、自动编辑备份）。主要安装方式是 Home Assistant Marketplace 集成，需 HA 2026.12.1+ 和管理员账户；另支持 app(add-on)、Docker、uvx/PyPI 运行，远程访问需 Nabu Casa 或反向代理。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 85 个工具覆盖搜索、控制、管理、监控、系统与安全
- 通过 MCP 开放标准连接任何支持 MCP 的 AI 应用
- Marketplace 集成一键安装，另提供 add-on/Docker/uvx 方式
- 只读模式、工具审批与自动编辑备份等安全机制

## 适用场景

- 用自然语言创建和排查智能家居自动化
- 让 Claude/ChatGPT 代为管理 Home Assistant 仪表盘与设备
- 通过 AI 助手批量控制设备与查看历史统计

## 场景标签

`工作流自动化` · 领域:效率与自动化

## 证据(README 行号)

> L40: You keep using the AI app you already know. HA-MCP gives it the tools to work with your Home Assistant. The two tal
> L93: The integration is the recommended way. If you prefer the **app (add-on)**, **Docker** or **uvx**, the Setup Wizard

## 星数曲线

```mermaid
xychart-beta
    title "homeassistant-ai/ha-mcp 星数(近 27 点)"
    x-axis ["2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-30", "2026-12-31", "2027-01-01", "2027-01-02"]
    y-axis "stars" 8211 --> 8722
    line [8253, 8272, 8287, 8311, 8346, 8373, 8386, 8401, 8418, 8432, 8444, 8454, 8472, 8483, 8493, 8504, 8524, 8536, 8552, 8557, 8570, 8590, 8614, 8664, 8673, 8680, 8680]
```

2026-12-04 8,253 → 2027-01-02 8,680（+427）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-30 · 置信度 high · 依据 README sha `d3c0ee4dec7e` · [字段定义](../../DATASET.md)*
