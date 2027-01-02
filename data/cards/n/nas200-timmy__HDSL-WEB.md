# nas200-timmy/HDSL-WEB

⭐ 25 · Java · GPL-3.0 · 推送 2027-01-01 · [GitHub](https://github.com/nas200-timmy/HDSL-WEB) · 个人维护 · 中文 README

**单容器网页面板：同一处安装与管理多种 AI agent 实例**

把桌面版 HDSL（Hello DeepSeek! Launcher）搬进浏览器的自托管面板：一个 JVM、一个端口（默认 3080）承载面板、REST、WebSocket 与各实例反向代理。以实例为单位隔离 HOME/工作区，网页模式与原生 TUI 共用同一份会话，终端以一次性 ticket 接入。另内置聊天页（多助手、流式输出）、HDSL Studio、转码、Minecraft 服务端（默认关）与插件市场。交付形态为 fat jar、Docker 镜像与 Windows 绿色 exe，运行需 JDK 17+ 或 Docker。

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

- 十余种 agent/工具品牌同面板管理，同一品牌装一次多实例共用
- 网页模式与原生 TUI 共用同一 home 与会话记录，关窗只算 detach
- 实例级隔离：独立 home、回环端口、一次性终端 ticket、双层密码
- 证书自签/上传/ACME 自动续期，数据集中在 /data 单目录备份

## 适用场景

- 在 NAS 或服务器上集中托管多个 AI agent 实例
- 通过浏览器和终端两种方式续做同一 agent 会话
- 自托管环境统一管理端口、证书与备份数据
- 搭建带转码与媒体播放的家庭服务器面板

## 场景标签

`聊天机器人` · 领域:对话与助手

## 证据(README 行号)

> L12: 打开网页 → 登录 → 建实例 → 点「启动」，在同一个域名、端口与证书下用 agent 自己的界面。除 dsh 外，
> L87: |多 Agent 品牌|十几种 Agent 与创作工具同面板管理，装一次多实例共用|品牌|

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
*卡片 v1 · prompt 1.4 · 生成 2027-01-02 · 置信度 mid · 依据 README sha `d5b2b328dd74` · [字段定义](../../DATASET.md)*
