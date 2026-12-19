# sl251/astrbot_plugin_antigravity_acp

⭐ 36 · Python · MIT · 推送 2026-12-19 · [GitHub](https://github.com/sl251/astrbot_plugin_antigravity_acp) · 个人维护 · 中文 README

**让 AstrBot 通过 ACP 协议接入 Google Antigravity 中 Gemini 模型的插件**

一个 AstrBot 插件，通过 ACP 协议与本机官方 agy CLI 以 stdio 通信，将 Antigravity 的模型能力接入 AstrBot 对话，无需 API Key 或反向代理，账号认证由官方客户端完成。功能包括思考强度调节、图片识别、MCP 工具调用（默认拒绝内置工具，外部工具由宿主审批）、WebUI 管理面板（运行监控、额度查询、会话管理与受控重建）。要求 AstrBot 4.29.4–4.31 与 Python 3.11+，README 明示存在账号验证/限流/停用风险。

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

- 通过官方 agy CLI 以 stdio/ACP 通信接入，无需 API Key
- 支持图片识别（Vision）、思考强度调节与 MCP 工具调用
- 内置 WebUI：运行监控、额度窗口、用量热力图与会话受控重建
- 工具权限控制：内置工具默认拒绝，外部工具经宿主审批

## 适用场景

- 在 AstrBot 机器人里使用 Antigravity 账号的 Gemini 模型对话
- 管理多个模型实例的会话池与额度用量监控
- 为聊天机器人配置受审批控制的 MCP 工具调用

## 场景标签

`聊天机器人` `多模态` · 领域:对话与助手

## 证据(README 行号)

> L8:  通过 ACP 协议，让 AstrBot 直接使用 Google Antigravity 中的 Gemini 模型。
> L28: 相比反代和直接调用非公开接口，本插件选择了更简单的接入方式：通过 ACP 协议与本机官方 `agy` 客户端通信，将 Antigravity 的模型能力接入 AstrBot。

## 星数曲线

```mermaid
xychart-beta
    title "sl251/astrbot_plugin_antigravity_acp 星数(近 16 点)"
    x-axis ["2026-11-20", "2026-11-22", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-18", "2026-12-19"]
    y-axis "stars" 8 --> 37
    line [10, 11, 14, 15, 16, 17, 18, 21, 22, 24, 28, 30, 31, 32, 34, 35]
```

2026-11-20 10 → 2026-12-19 35（+25）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `675234cefba1` · [字段定义](../../DATASET.md)*
