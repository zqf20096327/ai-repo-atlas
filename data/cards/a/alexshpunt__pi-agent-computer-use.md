# alexshpunt/pi-agent-computer-use

⭐ 116 · TypeScript · MIT · 推送 2026-12-31 · [GitHub](https://github.com/alexshpunt/pi-agent-computer-use) · [官网](https://pi.dev/packages/pi-agent-computer-use) · 个人维护

**让 Pi 编码代理操作 Windows 程序与网页的计算机使用扩展包**

为 Pi 编码代理提供计算机使用能力的 npm 包：向 Pi shell 注入两个命令——desktop-axi（经原生 UI 树控制 Windows 程序窗口，含 Cua Driver 分支）与 agent-browser（来自 Vercel，用本机 Chrome 控制网页）。代理以普通命令读取窗口/页面快照、执行点击输入、复查结果，无需加载工具或配置。安全机制包括 Escape 三次中止、会话专属浏览器 30 分钟空闲关闭。面向使用 Pi 代理并希望其操作本机应用的用户。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- desktop-axi 命令读取 Windows 程序原生 UI 树并模拟输入
- agent-browser 为每个 Pi 会话提供独立浏览器（空闲 30 分钟自动关闭）
- Escape 三次按下可停止代理的桌面操作，需 resume 才继续
- 远程可通过 --machine HOST 经 SSH 控制 Windows 计算机

## 适用场景

- 让代理代为操作本机编辑器、填写表单
- 通过自然语言让代理检查设置窗口内容
- 自动化浏览器网页操作流程

## 场景标签

`编码 Agent` `浏览器自动化` `GUI 自动化` · 领域:效率与自动化

## 证据(README 行号)

> L5:  Lets your Pi agent use Windows programs and web pages: it reads the window, clicks, types and checks what happened.
> L16: The package puts two programs into the shell of the Pi coding agent and tells the agent about them:
> L41: pi install npm:pi-agent-computer-use

## 星数曲线

```mermaid
xychart-beta
    title "alexshpunt/pi-agent-computer-use 星数(近 9 点)"
    x-axis ["2026-12-02", "2026-12-03", "2026-12-06", "2026-12-13", "2026-12-18", "2026-12-19", "2026-12-27", "2026-12-28", "2027-01-01"]
    y-axis "stars" 108 --> 117
    line [109, 112, 111, 112, 115, 114, 115, 116, 116]
```

2026-12-02 109 → 2027-01-01 116（+7）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-01 · 置信度 high · 依据 README sha `f259ada72ae7` · [字段定义](../../DATASET.md)*
