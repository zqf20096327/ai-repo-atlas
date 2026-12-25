# znjhahaha/Codex-Pocket

⭐ 17 · Kotlin · MIT · 推送 2026-12-16 · [GitHub](https://github.com/znjhahaha/Codex-Pocket) · [官网](https://codex-pocket.pages.dev) · 个人维护 · 中文 README

**用 Android 手机远程查看进度、审 Diff 并审批 Codex 任务**

由本地 Rust 桥接与端到端加密链路组成的远程控制工具：Windows 电脑端与 Android 手机端配合，读取并接管电脑上已有的 Codex 桌面或 CLI 原生会话，提供会话流式阅读、子代理状态查看、逐行 Diff 评论、命令审批、模型与思考强度切换、灵感笔记一键实施、用量统计与文件浏览等功能。支持局域网直连、Cloudflare 隧道与自建加密中转三种线路，执行位置可切换为已配对电脑、Linux SSH 主机或 Android 本机。所有核心端以 MIT 协议开源；电脑需保持开机联网，手机端不接收 API Key。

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

- 跟随桌面模式直接读写 Codex 原生会话，手机与电脑共享同一上下文
- 逐行审阅 Diff、命令审批与 Steer 引导等远控干预能力
- 局域网直连、Cloudflare 隧道与自建加密中转三种连接方式
- 执行位置支持 Windows 电脑、Linux SSH 服务器与 Android 本机

## 适用场景

- 离开工位时用手机跟进电脑上的 Codex 长任务并审批命令
- 在手机上逐行评论代码改动并回传给会话
- 把一句话灵感随时记下，之后交给 Codex 在项目里实施
- 通过 SSH 直连 Linux 开发服务器跑 Codex 任务

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L14:  社区个人开源项目（MIT License），与 OpenAI 官方产品没有任何隶属关系。连接电脑使用时，电脑需保持开机并联网。
> L20: 在电脑上让 Codex 跑重构、排查问题或多子代理长任务时，离开工位就只能干等。**Codex Pocket** 通过本地 Rust 桥接与端到端加密链路，让你用 Android 手机无缝衔接电脑上的开发任务：
> L22: - **真正接管同一个原生会话**：默认采用「跟随桌面」模式，直接读写 Codex 桌面端的原生会话，手机和电脑看到同一份上下文，不另起割裂的聊天壳；也可以显式选用「独立 CLI」，任务空闲后安全交还桌面端。

## 星数曲线

```mermaid
xychart-beta
    title "znjhahaha/Codex-Pocket 星数(近 4 点)"
    x-axis ["2026-12-20", "2026-12-22", "2026-12-24", "2026-12-25"]
    y-axis "stars" 14 --> 18
    line [15, 16, 17, 17]
```

2026-12-20 15 → 2026-12-25 17（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `00ef7073c988` · [字段定义](../../DATASET.md)*
