# HaseebKhalid1507/capri-syn

⭐ 45 · Rust · MIT · 推送 2026-11-25 · [GitHub](https://github.com/HaseebKhalid1507/capri-syn) · 个人维护

**把 Edgerunners 的 Capri 做成桌面宠物，接 agent 会话陪你干活**

Rust + GPUI 编写的桌面伴侣应用，角色为《赛博朋克：边缘行者》中 Capri 的非官方粉丝项目。核心行为：栖于窗口边缘、漫游、打盹、扑咬光标等由两个后台驱动循环控制；同时内置一个 Synaps agent 会话，通过快捷键唤起的 Line 输入、语音唤醒 "Hey Capri"（whisper.cpp 语音识别 + Kokoro 语音合成，均在本地 CPU 运行）与用户交互，可代为执行命令和编辑文件。支持 Linux（X11/Wayland）与 Windows 11。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 栖窗、漫游、打盹、扑光标等自主桌面行为（45 次/小时上限）
- 内置 Synaps agent 会话，可运行命令、编辑文件，风险工具调用需长按确认
- 语音链路：whisper.cpp 语音识别 + Kokoro 语音合成，本地 CPU 运行
- 登录账号、API key 或本地模型三种接入方式

## 适用场景

- 在桌面上养一只会自主活动的桌面宠物
- 通过语音或快捷键与 agent 对话，让它在你机器上执行任务
- agent 需要确认时，宠物走到当前窗口提醒你

## 场景标签

`AI 助手` · 领域:对话与助手

## 证据(README 行号)

> L35: **Capri lives on your desktop.** She sits on your windows, wanders off when she's bored, naps when you're
> L39: on your machine, and comes over when she needs a yes from you. Her brain is the real thing: an agent
> L119: - **She's a real agent. Treat her like one.** Her session can run commands and edit files as you. A

## 星数曲线

```mermaid
xychart-beta
    title "HaseebKhalid1507/capri-syn 星数(近 17 点)"
    x-axis ["2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-11"]
    y-axis "stars" 0 --> 49
    line [3, 4, 5, 18, 20, 23, 26, 27, 28, 30, 34, 39, 41, 43, 44, 45, 45]
```

2026-11-20 3 → 2026-12-11 45（+42）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-06 · 置信度 high · 依据 README sha `fce54e3463c4` · [字段定义](../../DATASET.md)*
