# YANGXULE1412/Agent-Me

⭐ 69 · Rust · Apache-2.0 · 推送 2026-12-31 · [GitHub](https://github.com/YANGXULE1412/Agent-Me) · [官网](https://github.com/YANGXULE1412/Agent-Me) · 个人维护 · 中文 README

**给多 AI 平台重度用户的多账号隔离工作台与协同工具**

基于 Tauri 2 的跨平台（macOS/Windows/Android/iOS）应用，为 Muse、Hark、豆包、ChatGPT 等多个 AI 平台提供账号隔离会话、额度同步、保活与故障转移。核心机制包括 WebView 会话隔离、AES-256-GCM 加密 Cookie 保险库、内置 Mihomo/Xray 代理池路由，以及多 AI 群聊（并行广播/接力协同）。未公证签名需 macOS 手动解除 quarantine；移动端 iOS 需自签安装。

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

- 多平台多账号隔离接入，含额度同步与低额自动故障转移
- 内置 Mihomo/Xray 代理池，支持订阅导入、测速与智能优选
- 多 AI 群聊：并行广播、串行交叉评审、接力协同（A2A）与指挥模式
- 桌面端保活架构：页面常驻钩子、账号预热与定时巡检

## 适用场景

- 同时管理多个 AI 平台账号并监控剩余额度
- 让多个 AI 账号在群聊中协同完成任务
- 在受限网络环境下为不同账号绑定不同代理节点
- 通过微信/QQ 远程操控 AI 群聊与单聊

## 场景标签

`多智能体` · 领域:Agent 开发

## 证据(README 行号)

> L7: 基于 Tauri 2 构建的跨平台（macOS / Windows / Android / iOS）多 AI 账号隔离工作台、实时无感保活与多智能体协同平台。安装后应用名称为 **AgentMe**（仓库：**YANGXULE141
> L17: - **左侧平台收纳器**：支持在左侧导航栏点击 **「平台」** 弹出勾选面板，自由决定哪些 AI 平台（Muse、Hark、Hey Momo、Cue、小豆、ChatGPT Dot 及自定义站点）固定在左侧栏，未固定的平台也可在
> L26:  - **外部 API / CLI / 自定义网页站点**：支持 OpenAI 兼容 API、本地 CLI（Claude Code / Codex 等）及任意隔离网页站点。

## 星数曲线

```mermaid
xychart-beta
    title "YANGXULE1412/Agent-Me 星数(近 9 点)"
    x-axis ["2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-30", "2026-12-31", "2027-01-01", "2027-01-02"]
    y-axis "stars" 30 --> 72
    line [33, 46, 48, 49, 48, 63, 66, 69, 69]
```

2026-12-24 33 → 2027-01-02 69（+36）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 mid · 依据 README sha `d984017af2e6` · [字段定义](../../DATASET.md)*
