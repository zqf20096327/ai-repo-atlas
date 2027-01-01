# kivio-app/kivio

⭐ 704 · Rust · MIT · 推送 2026-12-31 · [GitHub](https://github.com/kivio-app/kivio) · [官网](https://kivio-desktop.xyz) · 组织维护 · 中文 README

**本地编码 CLI 的多代理编排桌面工作台**

Tauri 桌面应用，自动探测并统一调度本机已装的 10 款编码 CLI（Claude Code、Codex CLI、Gemini CLI 等），提供跨代理派工、Git Worktree 隔离与行级 Diff 审查；内置纯 Rust Agent 引擎（最高 32 路并发子代理），支持 API Key、中转服务与本地模型。另含数字员工（Bots）、13 平台消息渠道、定时/可视化自动化工作流，以及翻译、截图 OCR、Lens 视觉问答辅助工具。提供 macOS/Windows 安装包与无头服务端 `kivio up`，数据保存在本机，无需注册账号。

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

- 自动探测 10 款本地编码 CLI，独立环境不污染 ~/.claude 等原生配置
- 纯 Rust 内置 Agent 引擎 kivio-agent-sdk，支持 32 路并发子代理与多密钥容灾
- 数字员工挂载 13 个消息平台（飞书/企业微信/Telegram 等）
- 四重翻译模式与系统/离线双 OCR（Apple Vision/Windows OCR/RapidOCR）

## 适用场景

- 在同一个工作台切换和编排本机多个编码 CLI 协作改代码
- 通过微信/飞书等 IM 接入数字员工并远程审批任务
- 划词、截图翻译与屏幕区域视觉问答
- 局域网/Tailscale 下用手机与多台电脑管理同一工作台

## 场景标签

`Agent 框架` `多智能体` `编码 Agent` `工作流自动化` · 领域:Agent 开发

## 证据(README 行号)

> L5: **macOS / Windows 本地多 CLI 编排工作台 · 纯 Rust Agent 引擎 · 数字员工与自动化**
> L42: - **支持 10 款外部 CLI 代理** — 自动探测本机 `Claude Code`、`Codex CLI`、`Antigravity`、`Gemini CLI`、`OpenCode`、`Grok CLI`、`Kimi CL
> L49: 除编排外部 CLI 代理外，Kivio 内置自研纯 Rust 引擎 `kivio-agent-sdk`。直接使用 API Key、中转服务或本地模型（Ollama / vLLM / LM Studio）时，内置运行时的工具循环与最

## 星数曲线

```mermaid
xychart-beta
    title "kivio-app/kivio 星数(近 18 点)"
    x-axis ["2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-26", "2026-12-31", "2027-01-01"]
    y-axis "stars" 610 --> 712
    line [618, 642, 644, 651, 657, 672, 679, 688, 697, 698, 693, 694, 693, 692, 693, 695, 704, 704]
```

2026-12-09 618 → 2027-01-01 704（+86）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-31 · 置信度 high · 依据 README sha `f6b6df374e77` · [字段定义](../../DATASET.md)*
