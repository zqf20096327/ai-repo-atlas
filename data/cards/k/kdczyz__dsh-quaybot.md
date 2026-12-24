# kdczyz/dsh-quaybot

⭐ 17 · Kotlin · MIT · 推送 2026-12-22 · [GitHub](https://github.com/kdczyz/dsh-quaybot) · 个人维护 · 中文 README

**给 AI Agent 用户：手机端 DSH 编排客户端，含加密中继与虚拟屏**

面向 AI Agent 编排与人机协同的 Android 客户端，用于连接自有或已授权的 DeepSeek Harness（DSH）主机或在手机本地自托管运行 DSH。提供手机端内置 BOT 虚拟浏览器（经 MCP 注册 8 项浏览器语义工具）、PC 端 DSH1 增量瓦片虚拟屏监控与触控接管、多 BOT 群聊调度（自动/主控模式、审批与接管推送），以及 E2EE v2 端到端加密中继（ECDH P-256 + HKDF-SHA256 + AES-256-GCM、零知识口令、PSK 轮换）。通过 GitHub Releases 获取 APK 或源码构建。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 手机端虚拟浏览器经 MCP 提供 8 项语义工具，支持前台零延迟接管
- PC 端 DSH1 增量瓦片协议虚拟屏，支持 NEED_HUMAN 人机协作求助
- E2EE v2 零信任加密中继：三种零明文认证方式与 PSK 在线轮换
- 多 BOT 群聊房间与独立模型/审批/会话槽位配置

## 适用场景

- 离开电脑后用手机查看并接管 PC 上 Agent 的图形界面操作
- 在手机上直接运行自托管 DSH，让 BOT 自主上网填表
- 跨公网远程控制家用主机时避免端口暴露
- 组建多 BOT 团队分工讨论并处理审批待办

## 场景标签

`多智能体` `浏览器自动化` `GUI 自动化` · 领域:Agent 开发

## 证据(README 行号)

> L6: 面向 AI Agent 编排与人机协同的开源原生 Android 客户端——集 E2EE v2 零信任加密中继 、 手机端内置 BOT 虚拟浏览器（MCP） 、 PC 端可交互 BOT 虚拟屏 、 多 BOT 群聊调度 、 零暴露 
> L57:  - 通过内置 `/mcp`（Streamable HTTP / JSON-RPC 2.0）自动注册至本机 DSH，向每个 BOT 原生提供 **8 项语义工具**：
> L91: QuayBot 通过同源鉴权通道 `/botmode/api/...` 深度集成 `dsh-quay-bot` 插件（宿主机未安装时支持在 BOT 页一键安装最新版），将单 Agent 对话升级为可编排的多 BOT 团队工作空间：

## 星数曲线

```mermaid
xychart-beta
    title "kdczyz/dsh-quaybot 星数(近 4 点)"
    x-axis ["2026-12-20", "2026-12-21", "2026-12-22", "2026-12-24"]
    y-axis "stars" 9 --> 18
    line [10, 13, 17, 17]
```

2026-12-20 10 → 2026-12-24 17（+7）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `c3d06ba09552` · [字段定义](../../DATASET.md)*
