# nicedreamzapp/browser-agent

⭐ 30 · Python · MIT · 推送 2026-12-24 · [GitHub](https://github.com/nicedreamzapp/browser-agent) · [官网](https://youtu.be/SIuMNa2k6Wc) · 组织维护

**让 AI agent 在你已登录浏览器的后台标签页中执行网页任务的工具**

由两部分组成：broker 是常驻后台的本地代理，占用浏览器调试端口（默认 9222），为每个 agent 分配独立后台标签页（lease 机制），阻止抢占用户正在使用的标签页，并在任务结束后关闭标签；agent 运行在 Apple Silicon Mac 上，使用本地模型理解任务并在真实浏览器与 shell 中执行步骤，不调用云端 API。broker 兼容任何讲 Chrome DevTools Protocol 的工具（Playwright、browser-use 等）。限制：Linux 无一行安装命令；新版 Chrome 需独立 profile。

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

- broker 为每个 agent 提供独立后台标签页的 lease 机制
- 检测真实键鼠输入，用户操作期间拒绝 agent 点击与按键
- 本地模型运行于 Apple Silicon，无云端 API
- 兼容 CDP 的任意工具可继续连接端口 9222

## 适用场景

- 让 AI 在已登录的网页邮箱后台整理收件箱
- 多个 agent 共用一个浏览器而互不干扰
- 自动填写隐私退出表单并在遇到验证码时停下询问

## 场景标签

`浏览器自动化` · 领域:效率与自动化

## 证据(README 行号)

> L17: browser-agent lets an AI agent use the web browser you already use, where you are already signed in, the way a care
> L29: It has two parts. **The broker** runs quietly in the background and gives every agent its own tab, kept apart from 
> L93: The repo is two pieces built to work together. **The agent** (`agent.py`): you type a task in plain English, a mode

## 星数曲线

```mermaid
xychart-beta
    title "nicedreamzapp/browser-agent 星数(近 2 点)"
    x-axis ["2026-11-26", "2026-12-25"]
    y-axis "stars" 29 --> 31
    line [30, 30]
```

2026-11-26 30 → 2026-12-25 30（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-25 · 置信度 mid · 依据 README sha `ac27f4e18713` · [字段定义](../../DATASET.md)*
