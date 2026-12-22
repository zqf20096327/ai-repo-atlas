# sl251/astrbot_plugin_antigravity_acp

⭐ 37 · Python · MIT · 推送 2026-12-20 · [GitHub](https://github.com/sl251/astrbot_plugin_antigravity_acp) · 个人维护 · 中文 README

**让 AstrBot 通过官方 Antigravity CLI 接入 Gemini 的插件**

AstrBot 的协议适配插件：通过 ACP 协议与本机 Google 官方 `agy` CLI 以 stdio 通信，将 Antigravity 内的 Gemini 模型接入 AstrBot 对话。支持思考档位调节、用户图片识别（Vision）、MCP 工具调用（工具交由 AstrBot 宿主审批，CLI 内置终端/写文件/浏览器默认拒绝）。内置双语 WebUI 面板提供运行监控、额度查询、会话管理与脱敏诊断。依赖已安装的官方 CLI 与 Google 账号登录，账号存在被验证或限流的风险，README 明确说明其与 Google 官方无关。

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

- 通过 ACP 协议 stdio 直连官方 `agy acp`，无需 API Key 或反代
- 支持思考强度调节、图片识别与 MCP 工具调用（宿主审批）
- 内置 WebUI：实时监控、额度查询、会话池管理与脱敏诊断报告
- 提供 429 熔断、防重放拦截、上下文防误压缩等稳定性机制

## 适用场景

- 让 AstrBot 机器人使用 Google Antigravity 账号内的 Gemini 模型对话
- 在聊天机器人中启用图片识别与 MCP 工具调用
- 通过 WebUI 面板监控会话池、Token 消耗与账号额度

## 场景标签

`聊天机器人` `模型网关` · 领域:Agent 开发

## 证据(README 行号)

> L8:  通过 ACP 协议，让 AstrBot 直接使用 Google Antigravity 中的 Gemini 模型。
> L28: 相比反代和直接调用非公开接口，本插件选择了更简单的接入方式：通过 ACP 协议与本机官方 `agy` 客户端通信，将 Antigravity 的模型能力接入 AstrBot。
> L30: 整个过程无需 API Key 或第三方中转，账号认证由官方客户端负责，工具调用则交由 AstrBot 管理。

## 星数曲线

```mermaid
xychart-beta
    title "sl251/astrbot_plugin_antigravity_acp 星数(近 17 点)"
    x-axis ["2026-11-23", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-22"]
    y-axis "stars" 9 --> 39
    line [11, 14, 15, 16, 17, 18, 21, 22, 24, 28, 30, 31, 32, 34, 35, 36, 37]
```

2026-11-23 11 → 2026-12-22 37（+26）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-21 · 置信度 high · 依据 README sha `df1b1f647c04` · [字段定义](../../DATASET.md)*
