# kivio-app/kivio

⭐ 651 · Rust · GPL-3.0 · 推送 2026-12-12 · [GitHub](https://github.com/kivio-app/kivio) · [官网](https://kivio-desktop.xyz) · 个人维护 · 中文 README

**桌面工作台：统一编排本机编码 CLI、Rust Agent 与屏幕 AI 工具**

基于 Tauri 的 macOS/Windows 桌面应用，把本机已装的 10 款编码 CLI（Claude Code、Codex、Gemini CLI 等）统一调度、支持会话导入与跨 CLI 派工，并内置纯 Rust 的 kivio-agent-sdk 引擎，可用 API Key、中转或本地模型运行工具循环与 32 路并发子代理。屏幕工具含四重翻译模式、系统/离线双 OCR 与 Lens 视觉问答，另有节点自动化、定时任务、论文双语精读等扩展。数据保存在本机，屏幕功能需授予辅助功能与屏幕录制权限。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `viral` | GPL-3.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 自动探测并接入 10 款本机编码 CLI，支持导入原生会话与跨 CLI 派工（内置本机 MCP 服务）
- 纯 Rust 引擎 kivio-agent-sdk，单进程内工具循环与最高 32 路并发子代理
- 四重翻译模式（快速/选中/截图 OCR/替换翻译）与 Lens 冻结屏幕视觉问答
- 类 n8n 可视化自动化画布、定时任务与 Kivio Study 论文双语对照翻译

## 适用场景

- 在一个界面切换调用本机多款编码 CLI 并互相派工审查
- 通过 Git Worktree 隔离多代理并行修改并做行级 Diff 审查
- 全局热键截图翻译或框选屏幕内容提问
- 论文 PDF 双语对照精读与多格式导出

## 场景标签

`工作流自动化` `编码 Agent` `OCR` `AI 助手` · 领域:效率与自动化

## 证据(README 行号)

> L20: 不必替换本机已装好的 Claude Code、Codex 或 Antigravity——Kivio 用一个 **~33 MiB** 的原生桌面应用，把 **10+ 本地编码 CLI 调度与跨代理派工**、**纯 Rust 内置 A
> L42: - **支持 10 款外部 CLI 代理** — 自动探测本机 `Claude Code`、`Codex CLI`、`Antigravity`、`Gemini CLI`、`OpenCode`、`Grok CLI`、`Kimi CL
> L49: 除编排外部 CLI 代理外，Kivio 内置自研纯 Rust 引擎 `kivio-agent-sdk`。直接使用 API Key、中转服务或本地模型（Ollama / vLLM / LM Studio）时，内置运行时的工具循环与最

## 星数曲线

```mermaid
xychart-beta
    title "kivio-app/kivio 星数(近 3 点)"
    x-axis ["2026-12-09", "2026-12-10", "2026-12-12"]
    y-axis "stars" 616 --> 646
    line [618, 642, 644]
```

2026-12-09 618 → 2026-12-12 644（+26）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-08 · 置信度 mid · 依据 README sha `ace1ba944668` · [字段定义](../../DATASET.md)*
