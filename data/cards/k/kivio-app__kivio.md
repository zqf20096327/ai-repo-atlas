# kivio-app/kivio

⭐ 693 · Rust · GPL-3.0 · 推送 2026-12-19 · [GitHub](https://github.com/kivio-app/kivio) · [官网](https://kivio-desktop.xyz) · 个人维护 · 中文 README

**给开发者的本地多编码 CLI 编排桌面工作台**

基于 Tauri 的原生桌面应用（亦有无头服务端 kivio up），将本机已装的 10 款编码 CLI（Claude Code、Codex、OpenCode 等）统一接入同一工作区，支持会话导入、跨 CLI 派工、Git Worktree 隔离与行级 Diff 审查；内置纯 Rust Agent 引擎（kivio-agent-sdk）提供最高 32 路并发子代理与一问多模型对比。另含数字员工（Bots）对接 13 个 IM 平台、可视化自动化画布、定时任务，以及翻译/截图 OCR/Lens 视觉问答辅助工具。无需注册账号，数据存本机。安装包为临时签名（未公证），macOS 需手动放行并授予辅助功能与屏幕录制权限。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `viral` | GPL-3.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 自动探测并接入 10 款本地编码 CLI，支持导入原生会话续聊
- 纯 Rust 内置 Agent 引擎，单进程内 32 路并发子代理与多模型并排对比
- 数字员工对接飞书/企业微信/Telegram 等 13 个消息平台
- 四重翻译模式与系统/离线双 OCR、Lens 屏幕视觉问答

## 适用场景

- 在同一工作台切换和管理多个编码 CLI 并跨代理派工审查
- 通过 IM 平台远程调度数字员工处理事项
- 用截图 OCR 与 Lens 处理屏幕上的外文或公式内容
- 通过自动化画布和定时任务串联 Bot 与命令流程

## 场景标签

`编码 Agent` `OCR` `工作流自动化` · 领域:效率与自动化

## 证据(README 行号)

> L5: **macOS / Windows 本地多 CLI 编排工作台 · 纯 Rust Agent 引擎 · 数字员工与自动化**
> L42: - **支持 10 款外部 CLI 代理** — 自动探测本机 `Claude Code`、`Codex CLI`、`Antigravity`、`Gemini CLI`、`OpenCode`、`Grok CLI`、`Kimi CL
> L49: 除编排外部 CLI 代理外，Kivio 内置自研纯 Rust 引擎 `kivio-agent-sdk`。直接使用 API Key、中转服务或本地模型（Ollama / vLLM / LM Studio）时，内置运行时的工具循环与最

## 星数曲线

```mermaid
xychart-beta
    title "kivio-app/kivio 星数(近 11 点)"
    x-axis ["2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20"]
    y-axis "stars" 610 --> 706
    line [618, 642, 644, 651, 657, 672, 679, 688, 697, 698, 693]
```

2026-12-09 618 → 2026-12-20 693（+75）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `71c05bbf0a22` · [字段定义](../../DATASET.md)*
