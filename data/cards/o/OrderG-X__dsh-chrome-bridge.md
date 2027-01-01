# OrderG-X/dsh-chrome-bridge

⭐ 21 · JavaScript · MIT · 推送 2026-12-31 · [GitHub](https://github.com/OrderG-X/dsh-chrome-bridge) · [官网](https://chromewebstore.google.com/detail/bippcbbbipppmhjkjomgdnjbooecbimo) · 个人维护 · 中文 README

**DSH 插件：让模型直接操控你正在用的 Chrome 浏览器**

DeepSeek Harness (DSH) 的浏览器桥接插件，通过 Chrome 原生消息管道与 chrome.debugger (CDP) 让 agent 在用户已有的 Chrome（含已登录会话）中打开页面、点击、填表、读取内容、截图与跨标签页操作，提供 16 个 browser_* 工具。区别于需每次手动确认或开放 TCP 端口的方案，它走 Native Messaging 与 0600 Unix socket，无端口监听；提供可见光标提示人工、受保护站点确认机制与 Stop DSH 紧急按钮。支持纯文本模型（编号快照）。本仓库不含 agent 本体。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 通过 Native Messaging + chrome.debugger CDP 操控真实 Chrome，复用已有登录会话
- 16 个 browser_* 工具：标签页、读取、点击、批量填表、导航、录屏（gif/mp4）等
- 支持纯文本模型用编号快照完成表单与后台流程，无需截图
- 可见光标、受保护域名 nonce 确认窗口与 Alt+Shift+X 紧急停止按钮

## 适用场景

- 让 agent 帮我填写网页表单或检查后台页面
- 对网站截图或录制操作过程为 gif
- 在已登录的 Chrome 里执行搜索、管理等浏览器内任务

## 场景标签

`浏览器自动化` · 领域:效率与自动化

## 证据(README 行号)

> L17: > **What it is:** a DeepSeek Harness (DSH) plugin that lets the model operate the Chrome you already use: open page
> L21: > **Install** on macOS, Windows or Linux with Chrome 116+. Add `dsh-chrome-bridge` from the DSH Plugins page, resta
> L74: DSH's agent  (provided by the harness — this repo ships none)

## 星数曲线

```mermaid
xychart-beta
    title "OrderG-X/dsh-chrome-bridge 星数(近 9 点)"
    x-axis ["2026-12-02", "2026-12-03", "2026-12-18", "2026-12-20", "2026-12-21", "2026-12-25", "2026-12-26", "2026-12-31", "2027-01-01"]
    y-axis "stars" 11 --> 22
    line [12, 13, 14, 15, 16, 17, 18, 21, 21]
```

2026-12-02 12 → 2027-01-01 21（+9）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 high · 依据 README sha `5bc52d28a996` · [字段定义](../../DATASET.md)*
