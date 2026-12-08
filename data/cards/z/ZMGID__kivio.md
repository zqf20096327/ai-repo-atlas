# ZMGID/kivio

⭐ 606 · Rust · GPL-3.0 · 推送 2026-12-06 · [GitHub](https://github.com/ZMGID/kivio) · [官网](https://kivio-desktop.xyz) · 组织维护 · 中文 README

**本地多 CLI 编排工作台：统一调度编码代理并内置 Rust Agent**

基于 Tauri/Rust 的 macOS 与 Windows 桌面工作台，不替换本机已装的编码 CLI，而是自动探测并统一调度 10 款外部代理（Claude Code、Codex、OpenCode 等），提供跨代理派工、Git Worktree 隔离与行级 Diff 审查；另内置纯 Rust 引擎 kivio-agent-sdk，支持 API Key、中转服务或本地模型，含最高 32 路并发子代理。屏幕级工具涵盖四重翻译、系统/离线 OCR 与 Lens 视觉问答，数据保存在本机、无需注册账号。安装包约 33 MiB，Windows 需 Edge WebView2。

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

- 自动探测 10 款本地编码 CLI 并支持跨代理派工与语音编排
- 内置纯 Rust Agent 引擎，单进程闭环工具循环与 32 路并发子代理
- 四重翻译模式与系统/离线双 OCR、Lens 屏幕视觉问答
- 类 n8n 可视化自动化画布与 Cron 定时任务

## 适用场景

- 在同一工作台切换并审查本机多个编码 CLI 的改动
- 用本地模型（Ollama/vLLM/LM Studio）跑内置 Agent 循环
- 通过全局热键截图 OCR 翻译或框选屏幕内容提问
- 用可视化画布串联触发器、Agent 与 HTTP 构建定时工作流

## 场景标签

`Agent 框架` `工作流自动化` `编码 Agent` `OCR` · 领域:Agent 开发

## 证据(README 行号)

> L32: ## 1. 本地多 CLI 接入与跨代理编排
> L49: 除编排外部 CLI 代理外，Kivio 内置自研纯 Rust 引擎 `kivio-agent-sdk`。直接使用 API Key、中转服务或本地模型（Ollama / vLLM / LM Studio）时，内置运行时的工具循环与最

## 星数曲线

```mermaid
xychart-beta
    title "ZMGID/kivio 星数(近 5 点)"
    x-axis ["2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-08"]
    y-axis "stars" 588 --> 607
    line [589, 593, 602, 606, 606]
```

2026-12-04 589 → 2026-12-08 606（+17）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-04 · 置信度 high · 依据 README sha `833393ba5c46` · [字段定义](../../DATASET.md)*
