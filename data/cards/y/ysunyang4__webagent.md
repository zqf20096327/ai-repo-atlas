# ysunyang4/webagent

⭐ 217 · JavaScript · GPL-3.0 · 推送 2026-12-16 · [GitHub](https://github.com/ysunyang4/webagent) · [官网](blog.ycu.de5.net) · 个人维护 · 中文 README

**将网页版 AI 助手接入本地 Nexus 执行层的桌面应用**

Nexbr 是 WebAgent 浏览器扩展的桌面后继版本：多账号、多窗口隔离（各自登录状态）地运行多家网页 AI，并通过两种方式让 AI 调用本地工具——GPT/Gemini 走 MCP，DeepSeek、Kimi、Qwen、豆包等网页 AI 走注入协议，由 AI 输出 nexus 代码块执行命令、读写文件并把结果回填对话。右侧面板提供提示注入、自动执行开关、数据掩码、执行日志等控制。本地工具执行需运行 Nexus 本地桥（127.0.0.1:8787/桥端口 47890）；无 Nexus 时仅作多账号浏览器。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `viral` | GPL-3.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- GPT/Gemini 通过 MCP 接入本地工具
- 多家网页 AI 通过 WebAgent 注入协议执行本地命令与文件操作
- 每窗口独立登录状态，多平台多账号并排运行
- 默认安全策略：自动执行关闭、结果数据掩码、危险操作需确认

## 适用场景

- 让网页版 AI 助手帮我运行本地命令和读写工作区文件
- 同时登录多家 AI 平台的多个账号并排使用
- 在保证数据掩码和操作确认的前提下自动化本地工作流

## 场景标签

`工作流自动化` `AI 助手` `浏览器自动化` · 领域:效率与自动化

## 证据(README 行号)

> L5: Nexbr is the desktop successor to the WebAgent browser extension: a multi-account web-AI desktop app with the full W
> L8: - **DeepSeek, Google AI Studio, Kimi, Qwen, Doubao, Z.ai, Duck.ai, Claude** and other web AIs: connect via the WebAg
> L21: Local tool execution requires the Nexus local bridge running on your machine (`127.0.0.1:8787` / bridge port `47890

## 星数曲线

```mermaid
xychart-beta
    title "ysunyang4/webagent 星数(近 19 点)"
    x-axis ["2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-10", "2026-12-13", "2026-12-17", "2026-12-18", "2026-12-19"]
    y-axis "stars" 162 --> 222
    line [167, 176, 185, 187, 188, 193, 195, 197, 198, 199, 201, 203, 205, 206, 208, 209, 211, 217, 217]
```

2026-11-20 167 → 2026-12-19 217（+50）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 high · 依据 README sha `7aa40a0fe818` · [字段定义](../../DATASET.md)*
