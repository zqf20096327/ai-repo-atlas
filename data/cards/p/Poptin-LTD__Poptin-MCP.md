# Poptin-LTD/Poptin-MCP

⭐ 37 · MIT · 推送 2026-12-07 · [GitHub](https://github.com/Poptin-LTD/Poptin-MCP) · [官网](https://poptin.com/) · 组织维护

**让 AI agent 通过自然语言管理 Poptin 邮件营销与弹窗的 MCP 服务器**

Poptin 官方 MCP 服务器，托管在 https://mcp.popt.in/mcp，通过 Streamable HTTP 与 OAuth 连接 AI 客户端到用户的 Poptin 账户。能力覆盖：创建与发送邮件营销活动（模板或自定义 HTML、测试发送、确认后定时）、分析邮件与弹窗/表单的浏览与转化数据、构建受众分群、管理已有弹窗和表单及联系人属性。仓库本身含文档、注册表元数据与客户端包；需有权限的 Poptin 账户及支持远程 MCP 的客户端。当前版本不支持通过 MCP 创建弹窗或编辑其视觉设计。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 自然语言创建、测试并确认发送或定时邮件营销活动
- 对比弹窗与表单的浏览、转化与转化率数据（按设备/流量来源）
- 基于联系人属性与订阅状态构建并保存受众分群
- 支持 ChatGPT、Claude、Cursor、Gemini CLI 等多种客户端接入

## 适用场景

- 用自然语言准备并定时发送邮件营销活动
- 让 AI 助手分析弹窗和表单的转化表现
- 为订阅用户快速构建可复用的受众分群

## 场景标签

 · 领域:营销/邮件自动化

## 证据(README 行号)

> L17: **Poptin MCP is the official connection between your AI agent and your
> L153: No. Poptin runs the server at `https://mcp.popt.in/mcp`. Your client connects to
> L154: it directly. This repository contains public documentation, registry metadata,

## 星数曲线

```mermaid
xychart-beta
    title "Poptin-LTD/Poptin-MCP 星数(近 3 点)"
    x-axis ["2026-11-16", "2026-12-12", "2026-12-13"]
    y-axis "stars" 35 --> 38
    line [36, 37, 37]
```

2026-11-16 36 → 2026-12-13 37（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-08 · 置信度 high · 依据 README sha `3dc5ead067c8` · [字段定义](../../DATASET.md)*
