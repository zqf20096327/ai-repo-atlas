# open-webui/portal

⭐ 98 · Python · AGPL-3.0 · 推送 2027-01-01 · [GitHub](https://github.com/open-webui/portal) · 组织维护

**把家中任意屏幕设备变为 AI agent 的物理显示界面**

Portal 由 Open WebUI 维护，是一个将已有屏幕（手机、平板、笔记本、电视、Chromecast、e-ink、ESP32 屏幕）作为 AI agent 输出目标的服务：设备上打开网页并经六位码配对审批，agent 通过 HTTP API 或 MCP（Streamable HTTP）将生成内容投送到指定命名屏幕，支持轮播世界时钟、航班/列车信息板、项目看板、计分板、浮层公告等界面。安装提供 uvx 命令与 agent 引导的 SETUP.md 流程；演示建议在隔离网络运行，日常使用需自设密钥。许可为 AGPL-3.0-only。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `viral` | AGPL-3.0 |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 无需专用硬件或原生应用，浏览器即可作为设备接入
- 提供 HTTP API 与 MCP 两种 agent 接入方式
- 设备配对采用六位码与管理端审批机制
- 通过 uvx 一条命令启动服务

## 适用场景

- 在厨房平板上显示每日晨报
- 把对话中生成的内容变成电视上的项目看板
- 将旧平板复用为门厅信息屏或闹钟

## 场景标签

 · 领域:AI agent 基础设施/智能家庭显示

## 证据(README 行号)

> L3: **Turn any device into a physical interface for your AI agents.**
> L45: If your agent can make HTTP requests, just point it at your Portal URL and give it an agent API key. Try this with 
> L52: **MCP** is also available by default. In Open WebUI or another MCP client, choose **Streamable HTTP**, append `/mcp

## 星数曲线

```mermaid
xychart-beta
    title "open-webui/portal 星数(近 3 点)"
    x-axis ["2026-12-31", "2027-01-01", "2027-01-02"]
    y-axis "stars" 75 --> 85
    line [76, 84, 84]
```

2026-12-31 76 → 2027-01-02 84（+8）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-31 · 置信度 high · 依据 README sha `9f2198caa9c6` · [字段定义](../../DATASET.md)*
