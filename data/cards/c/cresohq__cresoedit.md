# cresohq/cresoedit

⭐ 44 · Rust · GPL-3.0 · 推送 2026-12-22 · [GitHub](https://github.com/cresohq/cresoedit) · [官网](https://edit.creso.dev) · 组织维护

**macOS/Linux 原生代码编辑器，内置多个 AI 编码 agent**

用 Rust 与 GPUI 编写、GPU 渲染的代码编辑器，非 Electron 且非 VS Code fork。除常规编辑能力（Quick Open、多光标、Git、终端、SSH 远程项目、19 套主题）外，内置统一的聊天界面接入九个 agent CLI（Codex、Claude Code、Cursor Agent、OpenCode、Copilot、Qwen Code、Pi、Grok 等），可在对话中切换 provider 与账号；Creso Pilot 按 `agent:ready` 标签逐个处理 GitHub issue 并产出 PR，支持 provider 回退、定时任务、离线 Whisper 语音输入与手机端 Remote Companion。无遥测，GPL-3.0。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `viral` | GPL-3.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `high` | 编译与系统依赖俱全 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 一个聊天 UI 接入九个 agent CLI，对话中可切换 provider 与账号
- Creso Pilot：按标签队列处理 GitHub issue，结束产出 PR，支持 provider 回退
- 离线 Whisper 语音输入（可下载至 Large Turbo 模型）与定时消息
- Remote Companion：QR 配对手机远程控制，默认关闭、不开端口

## 适用场景

- 在同一个窗口里并排使用 Claude Code 和 Codex 处理代码任务
- 给 issue 打上 agent:ready 标签让 Pilot 自动逐个完成并开 PR
- 在手机上查看 agent 对话、审批工具权限并控制 Pilot
- 需要非 Electron 的原生编辑器并保留 Git/SSH/终端工作流

## 场景标签

`编码 Agent` `语音识别` · 领域:编码与开发

## 证据(README 行号)

> L7:  Run Claude Code and Codex side by side in a native code editor for Linux and macOS.
> L41: - **Truly native.** Written in Rust on GPUI and rendered on the GPU. No Electron, no WebView, and not a VS Code for
> L42: - **Bring your own agent.** Nine agent CLIs in one chat UI. Turn on the ones you use, switch provider or account mi

## 星数曲线

```mermaid
xychart-beta
    title "cresohq/cresoedit 星数(近 14 点)"
    x-axis ["2026-12-05", "2026-12-06", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23"]
    y-axis "stars" 3 --> 47
    line [6, 8, 9, 13, 15, 18, 32, 37, 38, 39, 40, 41, 42, 44]
```

2026-12-05 6 → 2026-12-23 44（+38）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-22 · 置信度 high · 依据 README sha `073c32c9c160` · [字段定义](../../DATASET.md)*
