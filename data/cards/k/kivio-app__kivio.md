# kivio-app/kivio

⭐ 698 · Rust · GPL-3.0 · 推送 2026-12-18 · [GitHub](https://github.com/kivio-app/kivio) · [官网](https://kivio-desktop.xyz) · 组织维护 · 中文 README

**统一编排本机编码 CLI 的桌面工作台，内置 Rust Agent 与屏幕工具**

基于 Tauri/Rust 的桌面应用：自动探测本机已装的 10 款编码 CLI（Claude Code、Codex、Gemini CLI、OpenCode 等），在同一工作台切换调用、导入原生会话、跨代理派工审查，并通过内置 MCP 服务与 Git Worktree 隔离并行修改；另含自研 kivio-agent-sdk 引擎（支持 API Key、中转与本地模型，32 路并发子代理）、四模式翻译、系统/离线双 OCR、Lens 视觉问答、数字员工与 13 平台 IM 接入。macOS/Windows 提供安装包，数据保存在本机，无需注册账号。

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

- 自动探测并编排 10 款本地编码 CLI，支持跨 CLI 派工与会话导入
- 纯 Rust 内置 Agent 引擎，单进程内 32 路并发子代理
- 四重翻译模式与系统/离线双 OCR（RapidOCR 可选安装）
- 数字员工可挂载 13 个 IM 平台，含 n8n 式自动化画布

## 适用场景

- 在同一个桌面界面管理并切换本机多个编码 CLI 代理
- 让不同 CLI 互相审查代码并按 Worktree 隔离并行修改
- 全局热键调用屏幕翻译、截图 OCR 与视觉问答
- 通过飞书/微信/QQ 等 IM 渠道远程接入数字员工

## 场景标签

`编码 Agent` `OCR` `工作流自动化` · 领域:效率与自动化

## 证据(README 行号)

> L20: 不必替换本机已装好的 Claude Code、Codex 或 Antigravity——Kivio 用一个 **~33 MiB** 的原生桌面应用，把 **10+ 本地编码 CLI 调度与跨代理派工**、**纯 Rust 内置 A
> L42: - **支持 10 款外部 CLI 代理** — 自动探测本机 `Claude Code`、`Codex CLI`、`Antigravity`、`Gemini CLI`、`OpenCode`、`Grok CLI`、`Kimi CL
> L49: 除编排外部 CLI 代理外，Kivio 内置自研纯 Rust 引擎 `kivio-agent-sdk`。直接使用 API Key、中转服务或本地模型（Ollama / vLLM / LM Studio）时，内置运行时的工具循环与最

## 星数曲线

```mermaid
xychart-beta
    title "kivio-app/kivio 星数(近 10 点)"
    x-axis ["2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19"]
    y-axis "stars" 610 --> 706
    line [618, 642, 644, 651, 657, 672, 679, 688, 697, 698]
```

2026-12-09 618 → 2026-12-19 698（+80）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 high · 依据 README sha `576a25463be8` · [字段定义](../../DATASET.md)*
