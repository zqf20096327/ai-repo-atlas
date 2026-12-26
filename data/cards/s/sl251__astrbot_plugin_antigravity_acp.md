# sl251/astrbot_plugin_antigravity_acp

⭐ 38 · Python · MIT · 推送 2026-12-23 · [GitHub](https://github.com/sl251/astrbot_plugin_antigravity_acp) · 个人维护 · 中文 README

**让 AstrBot 通过 ACP 协议接入 Antigravity Gemini 模型的插件**

AstrBot 插件，通过本机 Google 官方 agy CLI 以 stdio/ACP 协议将 Antigravity 中的 Gemini 模型接入 AstrBot 对话，无需 API Key，账号认证由官方客户端完成。支持思考强度调节、用户图片识别（Vision）、MCP 工具调用（权限由宿主审批）、429 熔断与会话复用，并提供 WebUI 管理面板做运行监控、额度查询与会话重建。限制：单账号自用，CLI 内置终端/写文件/浏览器操作保持禁用，账号存在被验证或限流的风险。要求 AstrBot >=4.29.4,<4.31 与 Python 3.11+。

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

- 通过官方 agy CLI 走标准 stdio/ACP 通信接入 Gemini，免 API Key
- 支持图片识别、思考强度档位（default 至 xhigh）与 MCP 工具调用
- WebUI 面板提供运行监控、额度查询、会话受控重建与用量热力图
- 工具权限管控：内置工具默认拒绝，外部工具经宿主审批

## 适用场景

- 在 AstrBot 机器人中通过官方账号调用 Gemini 模型对话
- 给聊天机器人接入图片识别与 MCP 工具能力
- 需要查看模型账号额度与每日用量的管理场景

## 场景标签

`聊天机器人` · 领域:对话与助手

## 证据(README 行号)

> L8:  通过 ACP 协议，让 AstrBot 直接使用 Google Antigravity 中的 Gemini 模型。
> L30: 相比反代和直接调用非公开接口，本插件选择了更简单的接入方式：通过 ACP 协议与本机官方 `agy` 客户端通信，将 Antigravity 的模型能力接入 AstrBot。
> L54: - **稳定性与宿主兼容**：支持 `AstrBot >=4.29.4, <4.31`（含 4.30.0 生产实机验收），具备 429 熔断与候选归因、交付正文/工具后防重放拦截、超时迟到工具结果无工具收尾、上下文防误压缩与斜杠命

## 星数曲线

```mermaid
xychart-beta
    title "sl251/astrbot_plugin_antigravity_acp 星数(近 17 点)"
    x-axis ["2026-11-27", "2026-11-28", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-22", "2026-12-25", "2026-12-26"]
    y-axis "stars" 13 --> 40
    line [15, 16, 17, 18, 21, 22, 24, 28, 30, 31, 32, 34, 35, 36, 37, 38, 38]
```

2026-11-27 15 → 2026-12-26 38（+23）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-23 · 置信度 high · 依据 README sha `8de23ff1af38` · [字段定义](../../DATASET.md)*
