# nas200-timmy/HDSL-WEB

⭐ 18 · Java · GPL-3.0 · 推送 2026-12-31 · [GitHub](https://github.com/nas200-timmy/HDSL-WEB) · 个人维护 · 中文 README

**自托管者的多 Agent 网页面板：单容器统一管理十余种 AI agent**

把桌面版启动器搬进浏览器的单容器面板：登录后创建实例并启动，在同一域名、端口与证书下使用各 agent 自己的网页或终端界面。支持 dsh、Kimi Code、OpenCode、Claude Web、Qwen Code 等十余个品牌实例，同品牌装一次多实例共用；每个实例有独立 home 与回环端口，终端经 WebSocket 就地打开并支持 detach 回放。另含聊天页、插件市场、GPU 转码、Minecraft 一键开服等功能；数据集中在 /data 卷。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `viral` | GPL-3.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 十余种 agent 品牌实例同面板管理，装一次共用
- 网页与原生 TUI 共用同一实例与会话，刷新只 detach 不中断
- 单 JVM 单端口承载面板、REST、WebSocket 与实例反代，含 ACME 证书
- 面板内置聊天页、原地终端、插件市场与 GPU 转码

## 适用场景

- 在 NAS 或服务器上统一部署和管理多个 AI agent 实例
- 通过浏览器远程使用各 agent 的网页与终端界面
- homelab 单容器部署，一个端口一张证书对外暴露服务

## 场景标签

 · 领域:开发者工具/自托管面板

## 证据(README 行号)

> L12: 打开网页 → 登录 → 建实例 → 点「启动」，在同一个域名、端口与证书下用 agent 自己的界面。除 dsh 外，
> L87: |多 Agent 品牌|十几种 Agent 与创作工具同面板管理，装一次多实例共用|品牌|
> L58: - **一个 JVM、一个端口**（默认 3080）：面板、REST、WebSocket、每个实例的反代全在同一个端口后面，同一张证书；外面再套 nginx/Caddy 也好配。

## 星数曲线

```mermaid
xychart-beta
    title "nas200-timmy/HDSL-WEB 星数(近 3 点)"
    x-axis ["2026-12-31", "2027-01-01", "2027-01-02"]
    y-axis "stars" 11 --> 19
    line [12, 18, 18]
```

2026-12-31 12 → 2027-01-02 18（+6）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-31 · 置信度 mid · 依据 README sha `ea8fe598170e` · [字段定义](../../DATASET.md)*
