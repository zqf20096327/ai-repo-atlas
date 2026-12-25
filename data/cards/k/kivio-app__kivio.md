# kivio-app/kivio

⭐ 693 · Rust · MIT · 推送 2026-12-24 · [GitHub](https://github.com/kivio-app/kivio) · [官网](https://kivio-desktop.xyz) · 个人维护 · 中文 README

**为本地编码 CLI（Claude Code/Codex 等）提供统一编排的桌面工作台**

Kivio Desktop 是一个原生桌面应用（~33 MiB，Tauri/Rust），把本机已装的 10+ 款编码 CLI 收进同一工作区：顶栏切换调用、跨 CLI 派工审查、Git Worktree 隔离与行级 Diff Dock，且不改写各 CLI 原生配置文件。另内置纯 Rust 引擎 kivio-agent-sdk（支持 API Key、中转或 Ollama/vLLM/LM Studio 本地模型）、数字员工 Bot 与 13 平台 IM 消息渠道、可视化自动化画布，以及可选的翻译、截图 OCR 与 Lens 视觉问答工具。数据保存在本机，无需注册账号。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 自动探测并接入 10 款本地编码 CLI，支持导入原生会话续聊
- 内置纯 Rust Agent 引擎，最高 32 路并发子代理
- 数字员工 Bot 挂载飞书/微信/QQ/Telegram 等 13 平台消息渠道
- 翻译/截图 OCR/Lens 视觉问答等桌面辅助工具（含离线 RapidOCR）

## 适用场景

- 把已装的多个编码 CLI 统一到一个桌面工作区管理和切换
- 让不同 AI 编码代理互相派工、交叉审查代码改动
- 给专项任务配置带长期记忆的数字员工并接入 IM 渠道
- 划词、截图翻译或对屏幕内容做多轮视觉问答

## 场景标签

`Agent 框架` `Agent 记忆` `编码 Agent` `OCR` · 领域:Agent 开发

## 证据(README 行号)

> L20: 不必替换本机已装好的 Claude Code、Codex 或 Antigravity——Kivio 用一个 **~33 MiB** 的原生桌面应用（亦支持无头服务端 `kivio up`），把 **10+ 本地编码 CLI 调度与
> L42: - **支持 10 款外部 CLI 代理** — 自动探测本机 `Claude Code`、`Codex CLI`、`Antigravity`、`Gemini CLI`、`OpenCode`、`Grok CLI`、`Kimi CL
> L49: 除编排外部 CLI 代理外，Kivio 内置自研纯 Rust 引擎 `kivio-agent-sdk`。直接使用 API Key、中转服务或本地模型（Ollama / vLLM / LM Studio）时，内置运行时的工具循环与最

## 星数曲线

```mermaid
xychart-beta
    title "kivio-app/kivio 星数(近 16 点)"
    x-axis ["2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25"]
    y-axis "stars" 610 --> 706
    line [618, 642, 644, 651, 657, 672, 679, 688, 697, 698, 693, 694, 693, 692, 693, 693]
```

2026-12-09 618 → 2026-12-25 693（+75）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-25 · 置信度 mid · 依据 README sha `a81391628c7d` · [字段定义](../../DATASET.md)*
