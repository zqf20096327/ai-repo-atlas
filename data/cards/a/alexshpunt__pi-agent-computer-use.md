# alexshpunt/pi-agent-computer-use

⭐ 111 · TypeScript · MIT · 推送 2026-12-07 · [GitHub](https://github.com/alexshpunt/pi-agent-computer-use) · [官网](https://pi.dev/packages/pi-agent-computer-use) · 个人维护

**让 Pi 编码代理操作 Windows 应用与浏览器的计算机使用扩展**

面向 Pi coding agent 的扩展包（npm 包/Pi package），为代理提供统一接口去发现、读取并操作 Windows 应用窗口、浏览器和显示器：通过 UI Automation 树与截图观察界面，用原生输入（点击、键入、拖拽、画笔、笔压时间线）执行动作，网页部分经 Playwright 快照与操作。每个动作返回回执（delivered/refused/unknown），支持 YOLO/Safe 两种模式、Windows Sandbox 隔离、SSH 远程机器、多会话共享桌面及三连 Escape 紧急停止。平台限定 Windows 与 WSL。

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

- 读取窗口 UI Automation 树与截图，元素带短提示可按提示指向按钮
- 原生输入支持画笔路径、键序保持、笔压与倾斜的时间线
- 网页经 Playwright：可自开 Chrome/Edge/Firefox 或附着到已运行浏览器及 Electron/CEF/WebView2
- YOLO/Safe 模式、Windows Sandbox、隔离会话与多代理轮流操作

## 适用场景

- 让代理替我操作桌面软件，如打开画图程序绘制图形
- 让代理填写浏览器表单并核对结果
- 在沙箱或远程机器上让多个代理并行操作各自窗口

## 场景标签

`浏览器自动化` `GUI 自动化` `编码 Agent` · 领域:效率与自动化

## 证据(README 行号)

> L5:  Lets your Pi agent use Windows apps and browsers: it reads the window, clicks, types, draws and checks what happene
> L37: Pi Agent Computer Use gives the Pi coding agent one interface for every Windows app, browsers included. The agent f

## 星数曲线

```mermaid
xychart-beta
    title "alexshpunt/pi-agent-computer-use 星数(近 17 点)"
    x-axis ["2026-11-10", "2026-11-11", "2026-11-13", "2026-11-14", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-23", "2026-11-26", "2026-11-28", "2026-11-30", "2026-12-03", "2026-12-06", "2026-12-09"]
    y-axis "stars" 56 --> 117
    line [61, 62, 64, 70, 85, 90, 94, 97, 101, 103, 104, 105, 108, 109, 112, 111, 111]
```

2026-11-10 61 → 2026-12-09 111（+50）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-09 · 置信度 high · 依据 README sha `d4e8adbe6dc3` · [字段定义](../../DATASET.md)*
