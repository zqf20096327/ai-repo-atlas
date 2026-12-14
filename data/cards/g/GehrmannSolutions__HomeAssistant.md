# GehrmannSolutions/HomeAssistant

⭐ 3 · TypeScript · MIT · 推送 2026-12-04 · [GitHub](https://github.com/GehrmannSolutions/HomeAssistant) · 个人维护

**给 Home Assistant 接本地小模型的 MCP 服务器，带审批 Web UI**

仓库含两个项目：ha-safe-mcp 是面向 Home Assistant 的自托管 MCP 服务器（161 个工具），附本地 Web UI 聊天界面，可接 Ollama 本地模型；安全机制包括写操作逐次审批、执行后回读实体状态确认、变更日志支持撤销、写权限默认关闭、凭据加密存储。另有 ha-diorama 3D 卡片（在上游 MIT 版本基础上增加墙体与平面图导入）和 Home Assistant YAML 配置包。以 Python 源码方式安装，另有 Docker 途径；开发由 AI agent HESTIA（Claude Code）参与完成。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 161 个工具的 Home Assistant MCP 服务器，写操作需逐次审批
- 执行后回读实体状态，变更日志支持撤销
- 本地 Web UI 聊天可接 Ollama 本地小模型
- 超过 600 个 Python 测试，演示环境可复现

## 适用场景

- 让本地小模型安全地控制 Home Assistant 家电
- 需要逐条审批和可撤销的自动化写操作场景
- 在 Lovelace 中展示带墙体结构的 3D 户型卡片

## 场景标签

`工作流自动化` `AI 助手` · 领域:效率与自动化

## 证据(README 行号)

> L10: |**ha-safe-mcp**|A self-hosted, safety-first MCP server for Home Assistant with 161 tools, plus a local web UI with
> L68: |**Production**|Only features that passed on dev reach a real home, through a separate MCP instance with its own to
> L98: - **You approve each write** in the web UI chat (approval card with the exact arguments); other MCP clients must

## 星数曲线

```mermaid
xychart-beta
    title "GehrmannSolutions/HomeAssistant 星数(近 2 点)"
    x-axis ["2026-12-13", "2026-12-14"]
    y-axis "stars" 2 --> 4
    line [3, 3]
```

2026-12-13 3 → 2026-12-14 3（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-12 · 置信度 mid · 依据 README sha `e795c07840f7` · [字段定义](../../DATASET.md)*
