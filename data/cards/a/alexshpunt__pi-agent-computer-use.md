# alexshpunt/pi-agent-computer-use

⭐ 116 · TypeScript · MIT · 推送 2027-01-01 · [GitHub](https://github.com/alexshpunt/pi-agent-computer-use) · [官网](https://pi.dev/packages/pi-agent-computer-use) · 个人维护

**让 Pi 编码代理操作 Windows 程序与网页的扩展包**

为 Pi coding agent 提供两个命令行程序：desktop-axi 通过原生 UI 树读取并操作 Windows 程序窗口（含 Cua Driver fork），agent-browser 读取并操作网页（来自 Vercel 的 agent-browser）。代理以普通命令方式运行它们：读取窗口或页面文本、按引用执行点击/输入、再次读取确认结果。支持连接已打开的 Chrome/Edge（经远程调试授权）、控制 Electron/WebView2 页面、通过 SSH 操作另一台 Windows 机器。需 Pi 与 Node.js 22+，Windows 10/11 x64 用于桌面控制。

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

- desktop-axi 读取原生 UI 树并执行点击/输入
- agent-browser 可接管自有浏览器或独立浏览器实例
- 通过 SSH 在另一台 Windows 计算机上执行同样操作
- 三击 Escape 可中止代理的桌面操作

## 适用场景

- 让代理在桌面应用中执行批量改名、填写表单
- 让代理在浏览器中操作已登录的网页
- 通过 SSH 让代理操作远程 Windows 机器

## 场景标签

`浏览器自动化` `GUI 自动化` · 领域:效率与自动化

## 证据(README 行号)

> L5:  Lets your Pi agent use Windows programs and web pages: it reads the window, clicks, types and checks what happened.
> L16: The package puts two programs into the shell of the Pi coding agent and tells the agent about them:

## 星数曲线

```mermaid
xychart-beta
    title "alexshpunt/pi-agent-computer-use 星数(近 8 点)"
    x-axis ["2026-12-03", "2026-12-06", "2026-12-13", "2026-12-18", "2026-12-19", "2026-12-27", "2026-12-28", "2027-01-02"]
    y-axis "stars" 110 --> 117
    line [112, 111, 112, 115, 114, 115, 116, 116]
```

2026-12-03 112 → 2027-01-02 116（+4）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-02 · 置信度 high · 依据 README sha `2920dfa9b015` · [字段定义](../../DATASET.md)*
