# nicedreamzapp/browser-agent

⭐ 30 · Python · MIT · 推送 2026-12-15 · [GitHub](https://github.com/nicedreamzapp/browser-agent) · [官网](https://youtu.be/SIuMNa2k6Wc) · 个人维护

**本地 AI 代理在你已登录的真实浏览器后台标签中执行网页任务**

由两部分组成：broker 是常驻本地的代理程序，接管浏览器调试端口（9222），通过租约机制给每个 AI 代理分配独立后台标签页，阻止代理抢夺或重载用户正在使用的标签，并兼容任何讲 CDP 的工具（Playwright、browser-use 等）；agent 是运行在 Apple Silicon Mac 上的本地模型助手，输入英文任务后由模型规划步骤并驱动浏览器与 shell，不经云端 API。安装脚本支持 Mac 与 Windows 一行命令，Linux 暂无一键安装；Chrome 136+ 需单独 profile 才能接入。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- broker 给每个代理独占标签租约，兼容 Playwright/browser-use 等 CDP 工具
- 检测真实键鼠输入，用户操作中时代理动作被拒绝
- 代理运行本地模型（Apple Silicon），无云端调用
- 任务结束后自动关闭代理自己开的标签页

## 适用场景

- 让 AI 在已登录的网站后台代办事务（如填隐私退出表单）
- 多个 AI 代理共享同一浏览器且互不干扰
- 保持自己屏幕不被代理接管的同时让代理干活

## 场景标签

`浏览器自动化` `AI 助手` · 领域:效率与自动化

## 证据(README 行号)

> L29: It has two parts. **The broker** runs quietly in the background and gives every agent its own tab, kept apart from 
> L93: The repo is two pieces built to work together. **The agent** (`agent.py`): you type a task in plain English, a mode

## 星数曲线

```mermaid
xychart-beta
    title "nicedreamzapp/browser-agent 星数(近 2 点)"
    x-axis ["2026-11-25", "2026-12-24"]
    y-axis "stars" 29 --> 31
    line [30, 30]
```

2026-11-25 30 → 2026-12-24 30（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 mid · 依据 README sha `c7b6813dd7c2` · [字段定义](../../DATASET.md)*
