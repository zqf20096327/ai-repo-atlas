# kdczyz/dsh-quaybot

⭐ 18 · Kotlin · MIT · 推送 2026-12-28 · [GitHub](https://github.com/kdczyz/dsh-quaybot) · 个人维护 · 中文 README

**Android+桌面端远程控制与聚合多 AI Agent 节点的客户端**

由 Android 客户端 QuayBot 与桌面客户端 acdRemote 组成，用于远程连接与编排自有 DSH/Antigravity/Codex/Hermes 四类 Agent 主机。提供手机端离线虚拟浏览器（8 项 MCP 语义工具）、PC 端 DSH1 增量瓦片虚拟屏与主屏幕共享、多 BOT 群聊调度与审批推送，跨公网经 E2EE v2/v3 零信任中继传输。支持四种接入方式：E2EE 网关、SSH 托管隧道、内网直连、手机 PRoot 自托管 DSH。Android 源码构建需 JDK 17+ 与 Android SDK 34。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 手机端内置 BOT 虚拟浏览器：VirtualDisplay + Chromium WebView 与 8 项 MCP 语义工具
- PC 端 DSH1 二进制增量瓦片流虚拟屏，支持 NEED_HUMAN 接管
- E2EE v2/v3 端到端加密中继，含 PSK 轮换与零知识口令认证
- 多 BOT 群聊房间、审批/提问高优推送与 Cron 定时例程

## 适用场景

- 离开电脑后用手机远程查看和接管 PC 上运行的 Agent
- 在手机本地无 PC 情况下自托管 DSH 并让 BOT 上网检索
- 跨公网安全连接家中主机而不暴露端口
- 将复杂任务拆给多个 BOT 分工协作与讨论

## 场景标签

`多智能体` · 领域:Agent 开发

## 证据(README 行号)

> L6: 面向 AI Agent 编排与人机协同的开源全端方案：Android 客户端 QuayBot 与 macOS / Windows / Linux 桌面宿主机客户端 acdRemote ——集 E2EE v2/v3 零信任加密中继 、
> L122: QuayBot 通过同源鉴权通道 `/botmode/api/...` 深度集成 `dsh-quay-bot` 插件（宿主机未安装时支持在 BOT 页一键安装最新版），将单 Agent 对话升级为可编排的多 BOT 团队工作空间
> L37: **QuayBot** 以原生 Android 架构重构整套控制面，围绕四大核心能力打造端云一体的 Agent 随身工作站：

## 星数曲线

```mermaid
xychart-beta
    title "kdczyz/dsh-quaybot 星数(近 5 点)"
    x-axis ["2026-12-20", "2026-12-21", "2026-12-22", "2027-01-01", "2027-01-02"]
    y-axis "stars" 9 --> 19
    line [10, 13, 17, 18, 18]
```

2026-12-20 10 → 2027-01-02 18（+8）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 mid · 依据 README sha `444370e08bd1` · [字段定义](../../DATASET.md)*
