# sl251/astrbot_plugin_antigravity_acp

⭐ 37 · Python · MIT · 推送 2026-12-22 · [GitHub](https://github.com/sl251/astrbot_plugin_antigravity_acp) · 个人维护 · 中文 README

**AstrBot 插件：经官方 Antigravity CLI 以 ACP 协议接入 Gemini**

AstrBot 的协议适配插件：本机调用 Google 官方 agy 命令行客户端，通过 ACP/stdio 通信将 Antigravity 中的 Gemini 模型接入 AstrBot 对话，账号认证由官方客户端完成，无需 API Key 或反代。支持思考档位调节、用户图片识别与 MCP 工具调用（工具权限默认拒绝、由宿主审批），内置 WebUI 提供运行监控、额度查询、会话管理与脱敏诊断。限制：不提供号池、破限或 CLI 内置终端/写文件/浏览器操作，账号存在被验证或限制的风险。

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

- 官方 CLI + ACP/stdio 接入，无需 API Key 或第三方中转
- 支持思考强度调节、图片识别（Vision）与 MCP 工具调用
- WebUI 管理面板：实时监控、额度窗口、用量热力图、会话受控重建
- 工具权限熔断、429 熔断与防重放等稳定性机制

## 适用场景

- 在 AstrBot 机器人中通过个人 Antigravity 账号使用 Gemini 对话
- 让机器人调用 MCP 工具并支持用户发图识图
- 集中查看账号额度与本地用量统计

## 场景标签

`聊天机器人` · 领域:对话与助手

## 证据(README 行号)

> L8:  通过 ACP 协议，让 AstrBot 直接使用 Google Antigravity 中的 Gemini 模型。
> L28: 相比反代和直接调用非公开接口，本插件选择了更简单的接入方式：通过 ACP 协议与本机官方 `agy` 客户端通信，将 Antigravity 的模型能力接入 AstrBot。
> L49: - **官方 CLI 接入**：原生 stdio 直连 `agy acp`，支持思考强度调节（`default` / `low` / `medium` / `high` / `xhigh`，可用档位由模型决定）、用户直接发送图片的

## 星数曲线

```mermaid
xychart-beta
    title "sl251/astrbot_plugin_antigravity_acp 星数(近 18 点)"
    x-axis ["2026-11-24", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-22", "2026-12-23"]
    y-axis "stars" 9 --> 39
    line [11, 14, 15, 16, 17, 18, 21, 22, 24, 28, 30, 31, 32, 34, 35, 36, 37, 37]
```

2026-11-24 11 → 2026-12-23 37（+26）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-22 · 置信度 high · 依据 README sha `492981f58456` · [字段定义](../../DATASET.md)*
