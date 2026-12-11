# gabeohp91/antigravity-outbox

⭐ 7 · C# · MIT · 推送 2026-12-09 · [GitHub](https://github.com/gabeohp91/antigravity-outbox) · 个人维护

**让 Antigravity AI 代理的命令逃出 exebox 在真实 Windows 桌面运行**

由托盘服务器 AntigravityOutbox.exe 与命令行客户端 outbox.exe 组成的工具：代理在 exebox（隐藏桌面+Job Object）中运行 outbox 命令，经命名管道转发到真实桌面上的 pwsh/cmd 执行，回传 stdout/stderr 与退出码。解决 GUI 程序不可见、命令结束即被杀、COM 无法附着到运行中程序（AutoCAD/Office）三类问题。纯 C#，用 Windows 自带 csc.exe 编译，无需运行时、安装器或管理员权限；支持环境变量转发、--detach、--timeout、命令树终止与日志。仅限 Windows 10/11。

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

- 经命名管道在真实桌面执行代理命令，GUI 应用可见且持续运行
- COM 自动化可附着到正在运行的 AutoCAD、Excel 等程序
- 转发全部 ANTIGRAVITY_* 环境变量与 stdin，回传精确退出码
- 纯 C# 用系统自带 csc.exe 编译，无需安装器与管理员权限

## 适用场景

- 让代理打开的 GUI 应用显示在真实桌面且不被结束
- 通过 COM 自动化操作正在运行的 AutoCAD/Office
- 运行长任务或分离启动服务器类作业并记录日志

## 场景标签

`GUI 自动化` · 领域:效率与自动化

## 证据(README 行号)

> L5: Run the commands of Google Antigravity's AI agent **outside exebox**, on your real Windows desktop: GUI apps actuall
> L11: - One small tray app plus one command-line client. Pure C#, compiled with the `csc.exe` that ships with Windows: no
> L19: Every `run_command` of Antigravity (App, IDE and the `agy` CLI) runs inside **exebox**: a hidden desktop `WinSta0\e

## 星数曲线

```mermaid
xychart-beta
    title "gabeohp91/antigravity-outbox 星数(近 3 点)"
    x-axis ["2026-12-09", "2026-12-10", "2026-12-11"]
    y-axis "stars" 3 --> 8
    line [4, 7, 7]
```

2026-12-09 4 → 2026-12-11 7（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-08 · 置信度 high · 依据 README sha `e242c51bf14e` · [字段定义](../../DATASET.md)*
