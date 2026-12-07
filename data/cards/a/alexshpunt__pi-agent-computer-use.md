# alexshpunt/pi-agent-computer-use

⭐ 111 · TypeScript · MIT · 推送 2026-12-06 · [GitHub](https://github.com/alexshpunt/pi-agent-computer-use) · [官网](https://pi.dev/packages/pi-agent-computer-use) · 个人维护

**给 Pi coding agent 加 Windows 应用与浏览器操控能力的扩展**

Pi coding agent 的扩展包：让 agent 通过原生 UI Automation 树、截图与真实输入操作 Windows 应用与浏览器。agent 查找窗口、读取控件树与截图，执行点击、键入、拖拽或浏览器动作，每次操作返回回执说明送达情况与变更内容。输入后台投递不打扰用户指针，支持 YOLO/Safe 模式、Windows Sandbox 隔离、多 agent 共享桌面轮流操作、三连 Escape 紧急停止。原生捕获来自其 Cua Driver fork，网页走 Playwright。平台限 Windows 与 WSL。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 读取窗口的 UI Automation 树与截图，元素带短提示可在截图上定位
- 后台窗口消息输入，多个 agent 可同时操作同一桌面
- Playwright 集成：开浏览器、附着运行中的 Chrome/Edge/Electron/WebView2
- Windows Sandbox 一次性隔离桌面与 SSH 远程机器操作

## 适用场景

- 让 coding agent 操控本机应用完成任务，如填表单、画图
- 在浏览器中自动化网页操作并读取控制台与网络日志
- 在沙箱中隔离运行不可信的 agent 桌面任务

## 场景标签

`浏览器自动化` `GUI 自动化` · 领域:效率与自动化

## 证据(README 行号)

> L1: Pi Agent Computer Use
> L5:  Lets your Pi agent use Windows apps and browsers: it reads the window, clicks, types, draws and checks what happene
> L37: Pi Agent Computer Use gives the Pi coding agent one interface for every Windows app, browsers included. The agent f

## 星数曲线

```mermaid
xychart-beta
    title "alexshpunt/pi-agent-computer-use 星数(近 19 点)"
    x-axis ["2026-11-02", "2026-11-08", "2026-11-10", "2026-11-11", "2026-11-13", "2026-11-14", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-23", "2026-11-26", "2026-11-28", "2026-11-30", "2026-12-03", "2026-12-06", "2026-12-07"]
    y-axis "stars" 0 --> 122
    line [6, 57, 61, 62, 64, 70, 85, 90, 94, 97, 101, 103, 104, 105, 108, 109, 112, 111, 111]
```

2026-11-02 6 → 2026-12-07 111（+105）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-29 · 置信度 high · 依据 README sha `e699e3e75a59` · [字段定义](../../DATASET.md)*
