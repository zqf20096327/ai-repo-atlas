# sl251/astrbot_plugin_antigravity_acp

⭐ 36 · Python · MIT · 推送 2026-12-19 · [GitHub](https://github.com/sl251/astrbot_plugin_antigravity_acp) · 个人维护 · 中文 README

**让 AstrBot 通过 ACP 协议接入 Antigravity Gemini 模型的插件**

AstrBot 的协议适配插件：在本机通过 stdio 与 Google 官方 agy CLI 进行 ACP 通信，将 Antigravity 账号内的 Gemini 模型接入 AstrBot 对话，无需 API Key 或反向代理。支持思考档位调节、用户图片识别与 MCP 工具调用（工具默认拒绝、由宿主审批），并提供双语 WebUI 面板做环境检测、官方登录、模型选择、运行监控、额度查询与会话管理。要求 AstrBot 4.29.4–4.30、Python 3.11+，并声明账号存在被限流或限制的风险。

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

- 经 ACP 协议直连官方 agy CLI，账号认证由官方客户端完成
- 支持图片识别（Vision）、思考档位调节与 MCP 工具调用
- 内置 WebUI：运行监控、额度窗口、用量热力图与会话受控重建
- 429 熔断、防重放拦截与会话隔离等稳定性机制

## 适用场景

- 在 AstrBot 机器人里使用 Antigravity 账号下的 Gemini 模型对话
- 给聊天机器人接入图片识别和 MCP 工具调用能力
- 通过面板监控模型用量、额度与会话池状态

## 场景标签

`聊天机器人` · 领域:对话与助手

## 证据(README 行号)

> L8:  通过 ACP 协议，让 AstrBot 直接使用 Google Antigravity 中的 Gemini 模型。
> L28: 相比反代和直接调用非公开接口，本插件选择了更简单的接入方式：通过 ACP 协议与本机官方 `agy` 客户端通信，将 Antigravity 的模型能力接入 AstrBot。
> L49: - **官方 CLI 接入**：原生 stdio 直连 `agy acp`，支持思考强度调节（`default` / `low` / `medium` / `high` / `xhigh`，可用档位由模型决定）、用户直接发送图片的

## 星数曲线

```mermaid
xychart-beta
    title "sl251/astrbot_plugin_antigravity_acp 星数(近 17 点)"
    x-axis ["2026-11-21", "2026-11-22", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-18", "2026-12-19", "2026-12-20"]
    y-axis "stars" 8 --> 38
    line [10, 11, 14, 15, 16, 17, 18, 21, 22, 24, 28, 30, 31, 32, 34, 35, 36]
```

2026-11-21 10 → 2026-12-20 36（+26）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-20 · 置信度 high · 依据 README sha `b32c6cec531c` · [字段定义](../../DATASET.md)*
