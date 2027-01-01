# nicedreamzapp/browser-agent

⭐ 32 · Python · MIT · 推送 2026-12-29 · [GitHub](https://github.com/nicedreamzapp/browser-agent) · [官网](https://youtu.be/SIuMNa2k6Wc) · 个人维护

**让 AI agent 在你已登录浏览器的后台标签中干活**

由两部分组成：broker 是常驻后台的本地代理，占用浏览器调试端口（9222），为每个 agent 分配独立后台标签（lease 机制），防止 agent 抢占或干扰用户正在使用的标签；agent 是运行在 Apple Silicon Mac 上的本地 AI 助手，用本地模型把英文任务拆解为浏览器与 shell 操作，不调用云端 API。支持 Mac/Windows/Linux 的一键安装脚本，Linux 暂无。依赖 CDP，兼容 Playwright、browser-use 等现有工具。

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

- broker 为每个 agent 提供独立后台标签的 lease 机制，任务结束自动关闭标签
- 检测真实键鼠输入（event.isTrusted），用户操作时 agent 让出标签
- bb-click 以截图定位按钮发送真实鼠标点击，并在 3 秒无变化时重试
- agent 本地模型运行于 Apple Silicon，无云端 API

## 适用场景

- 让 AI 代办已登录网站上的杂事（如填写隐私退出表单、整理 webmail）
- 多个 AI agent 在同一浏览器中并行工作互不干扰
- 用 Playwright/browser-use 等现有 CDP 工具接入 broker 获得标签隔离

## 场景标签

`浏览器自动化` · 领域:效率与自动化

## 证据(README 行号)

> L29: It has two parts. **The broker** runs quietly in the background and gives every agent its own tab, kept apart from 
> L93: The repo is two pieces built to work together. **The agent** (`agent.py`): you type a task in plain English, a mode
> L95: The broker works with any tool that speaks the Chrome DevTools Protocol (Playwright, chrome-devtools-mcp, agent-bro

## 星数曲线

```mermaid
xychart-beta
    title "nicedreamzapp/browser-agent 星数(近 3 点)"
    x-axis ["2026-12-02", "2026-12-31", "2027-01-01"]
    y-axis "stars" 29 --> 33
    line [30, 31, 32]
```

2026-12-02 30 → 2027-01-01 32（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-28 · 置信度 low · 依据 README sha `94d33e8af6c1` · [字段定义](../../DATASET.md)*
