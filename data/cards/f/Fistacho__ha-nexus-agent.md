# Fistacho/ha-nexus-agent

⭐ 16 · Python · MIT · 推送 2026-12-10 · [GitHub](https://github.com/Fistacho/ha-nexus-agent) · 个人维护

**让 AI 助手通过 MCP 管理和操作 Home Assistant 的服务器**

面向 Home Assistant 的 MCP 服务器，提供 354 个覆盖 32 个域的工具：实体管理、自动化增删改查、仪表盘编辑与截图、Card Builder、能源与统计、ESPHome/LVGL、Node-RED、Supervisor、git 版本管理、WebSocket 订阅等。以 HA Add-on 或 Docker 镜像运行，也可从源码独立部署；经 Streamable HTTP 传输、Bearer API key 认证。内置服务器级只读模式、写操作确认门、恢复点与 BM25 工具搜索以缩减工具列表。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 354 个单一职责工具，带类型化参数与面向模型的描述
- 服务器级 read-only 模式、18 个工具的 confirm 门控、git/恢复点回滚
- dashboards_screenshot 渲染 PNG 供助手自查构建结果
- 支持 7 种以上 MCP 客户端的即贴配置生成 Web UI

## 适用场景

- 用自然语言让助手关闭全屋灯光、查询不可用传感器原因
- 让助手生成并检查客厅仪表盘卡片后截图确认
- 让助手编译 ESPHome 显示并 OTA 刷写、查看日志
- 让助手汇总待更新/待修复项并按风险分组

## 场景标签

 · 领域:智能家居/工具

## 证据(README 行号)

> L3: # Nexus Agent — MCP for Home Assistant
> L6: 354 tools across 32 domains · Home Assistant add-on or Docker · MIT

## 星数曲线

```mermaid
xychart-beta
    title "Fistacho/ha-nexus-agent 星数(近 4 点)"
    x-axis ["2026-12-02", "2026-12-13", "2026-12-25", "2026-12-31"]
    y-axis "stars" 14 --> 17
    line [16, 15, 16, 16]
```

2026-12-02 16 → 2026-12-31 16（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-29 · 置信度 mid · 依据 README sha `d91b65b9046c` · [字段定义](../../DATASET.md)*
