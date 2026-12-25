# YANGXULE1412/Agent-Me

⭐ 46 · Rust · Apache-2.0 · 推送 2026-12-24 · [GitHub](https://github.com/YANGXULE1412/Agent-Me) · [官网](https://github.com/YANGXULE1412/Agent-Me) · 个人维护 · 中文 README

**多 AI 账号隔离工作台：保活、额度同步与多智能体群聊协同**

基于 Tauri 2 的跨平台应用，为多个 AI 平台账号（Muse、Hark、小豆、ChatGPT Dot 等）提供会话隔离、额度同步与账号管理；通过页面常驻保活避免后台连接断开，内置 Mihomo/Xray 代理池做节点测速与绑定，支持 4 种多智能体群聊编排、定时任务、低额告警自动切换备用号，并可经微信/QQ 机器人远程操控。桌面端提供安装包，Android/iOS 提供 APK 与需自签的 IPA；跨端加密同步可自建 Docker 或 Cloudflare Workers 服务端。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 多平台账号独立会话隔离与额度环形进度展示
- Live Deck 叠层与 Page Visibility 常驻钩子，防止后台断连
- 内置 Mihomo/Xray 代理池，订阅导入、测速与一键节点绑定
- 4 种群聊编排模式（并行广播/串行交叉评审/A2A/指挥官派活）

## 适用场景

- 在同一桌面同时管理多个 AI 平台账号并实时查看剩余额度
- 让多个 AI 账号在群聊中并行或接力协同完成任务
- 受限网络环境下为各账号绑定代理节点
- 主账号限额时自动切换同平台备用号，保障定时任务不中断

## 场景标签

`多智能体` · 领域:Agent 开发

## 证据(README 行号)

> L7: 基于 Tauri 2 构建的跨平台（macOS / Windows / Android / iOS）多 AI 账号隔离工作台、实时无感保活与多智能体协同平台。安装后应用名称为 **AgentMe**（仓库：**YANGXULE141
> L26:  - **外部 API / CLI / 自定义网页站点**：支持 OpenAI 兼容 API、本地 CLI（Claude Code / Codex 等）及任意隔离网页站点。

## 星数曲线

```mermaid
xychart-beta
    title "YANGXULE1412/Agent-Me 星数(近 2 点)"
    x-axis ["2026-12-24", "2026-12-25"]
    y-axis "stars" 32 --> 47
    line [33, 46]
```

2026-12-24 33 → 2026-12-25 46（+13）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-24 · 置信度 high · 依据 README sha `1a79bdc1aa83` · [字段定义](../../DATASET.md)*
