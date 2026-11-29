# alexshpunt/pi-agent-computer-use

⭐ 108 · TypeScript · MIT · 推送 2026-11-28 · [GitHub](https://github.com/alexshpunt/pi-agent-computer-use) · [官网](https://pi.dev/packages/pi-agent-computer-use) · 个人维护

**让 Pi 编码 agent 操作 Windows 应用与浏览器的 computer-use 扩展**

为 Pi 编码 agent 提供统一的桌面操作接口：agent 可查找窗口、读取 UI Automation 树与截图，随后执行点击、输入、拖拽、绘制笔迹等原生输入，网页操作经由 Playwright 完成。每次动作返回 receipt（delivered/refused/unknown）并报告窗口变化。提供 YOLO/Safe 两种模式、Windows Sandbox 隔离、多会话共用桌面、三击 Escape 紧急停止等机制。平台限定 Windows 与 WSL，原生捕获与输入基于 Cua Driver 的 fork（alexshpunt/cua）。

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

- 每个动作有独立类型化工具（computer_click/type/wait 等），经 tool_search 按需加载
- UI Automation 树 + 截图 + 元素提示标注，支持按 ref/locator/point 定位
- 动作 receipt 机制区分 delivered/refused/unknown，并报告变化区域
- Windows Sandbox 隔离会话与多 agent 共用桌面的轮转调度

## 适用场景

- 让 agent 代为填写浏览器表单、操作设置窗口等桌面任务
- 驱动 GIMP 等绘图软件按参考图作画并自查修正
- 在沙箱或远程机器上隔离运行 agent 桌面操作

## 场景标签

`浏览器自动化` `GUI 自动化` `编码 Agent` · 领域:效率与自动化

## 证据(README 行号)

> L5:  Lets your Pi agent use Windows apps and browsers: it reads the window, clicks, types, draws and checks what happene
> L37: Pi Agent Computer Use gives the Pi coding agent one interface for every Windows app, browsers included. The agent f
> L48: Native capture and input come from our fork of Cua Driver, alexshpunt/cua. It adds the Windows features computer us

## 星数曲线

```mermaid
xychart-beta
    title "alexshpunt/pi-agent-computer-use 星数(近 16 点)"
    x-axis ["2026-11-02", "2026-11-08", "2026-11-10", "2026-11-11", "2026-11-13", "2026-11-14", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-23", "2026-11-26", "2026-11-28", "2026-11-29"]
    y-axis "stars" 0 --> 118
    line [6, 57, 61, 62, 64, 70, 85, 90, 94, 97, 101, 103, 104, 105, 108, 108]
```

2026-11-02 6 → 2026-11-29 108（+102）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-28 · 置信度 high · 依据 README sha `64daf282b7cd` · [字段定义](../../DATASET.md)*
