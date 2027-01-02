# sl251/astrbot_plugin_antigravity_acp

⭐ 38 · Python · MIT · 推送 2026-12-30 · [GitHub](https://github.com/sl251/astrbot_plugin_antigravity_acp) · 个人维护 · 中文 README

**AstrBot 插件：经官方 Antigravity CLI 以 ACP 接入 Gemini**

面向 AstrBot 用户的插件，通过 ACP 协议与本机 Google 官方 agy CLI 以 stdio 通信，将 Antigravity 账号下的 Gemini 模型接入 AstrBot 对话，支持思考档位调节、图片识别与 MCP 工具调用，账号认证由官方客户端负责，无需 API Key。内置 WebUI 管理面板提供运行监控、额度查询、会话管理与工具权限控制；工具默认拒绝，需宿主审批。要求 AstrBot 4.29.4–4.31、Python 3.11+，并自行安装官方 agy CLI。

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

- 通过 ACP 协议 stdio 直连官方 agy CLI，无需 API Key 与反代
- 支持思考强度调节、图片识别（Vision）与 MCP 工具调用
- WebUI 面板：实时监控、额度查询、会话池管理与用量热力图
- 工具权限默认拒绝，429 熔断与防重放拦截

## 适用场景

- 在 AstrBot 机器人里用 Antigravity 账号调用 Gemini 对话
- 需要 MCP 工具调用与图片输入的聊天机器人接入
- 监控和管理模型会话、额度与用量统计

## 场景标签

`聊天机器人` · 领域:对话与助手

## 证据(README 行号)

> L8:  通过 ACP 协议，让 AstrBot 直接使用 Google Antigravity 中的 Gemini 模型。
> L30: 相比反代和直接调用非公开接口，本插件选择了更简单的接入方式：通过 ACP 协议与本机官方 `agy` 客户端通信，将 Antigravity 的模型能力接入 AstrBot。
> L51: - **官方 CLI 接入**：原生 stdio 直连 `agy acp`，支持思考强度调节（`default` / `low` / `medium` / `high` / `xhigh`，可用档位由模型决定）、用户直接发送图片的

## 星数曲线

```mermaid
xychart-beta
    title "sl251/astrbot_plugin_antigravity_acp 星数(近 13 点)"
    x-axis ["2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-22", "2026-12-25", "2027-01-02"]
    y-axis "stars" 20 --> 39
    line [21, 22, 24, 28, 30, 31, 32, 34, 35, 36, 37, 38, 38]
```

2026-12-03 21 → 2027-01-02 38（+17）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-02 · 置信度 high · 依据 README sha `deeb0ff7d169` · [字段定义](../../DATASET.md)*
