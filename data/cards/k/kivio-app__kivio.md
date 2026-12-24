# kivio-app/kivio

⭐ 693 · Rust · MIT · 推送 2026-12-22 · [GitHub](https://github.com/kivio-app/kivio) · [官网](https://kivio-desktop.xyz) · 组织维护 · 中文 README

**编排本地编码 CLI 与自研 Rust Agent 的桌面工作台**

基于 Tauri 的 macOS/Windows 桌面应用，将本机已装的 10 款编码 CLI（Claude Code、Codex CLI、Gemini CLI、OpenCode 等）统一到同一工作台切换调用、审查代码改动并跨代理派工；内置纯 Rust 引擎 kivio-agent-sdk，支持 API Key、中转或本地模型，最高 32 路并发子代理。另提供数字员工（Bots）挂载 13 个 IM 平台、可视化自动化画布、定时任务、知识库，以及翻译/截图 OCR/Lens 视觉问答等屏幕辅助工具。提供安装包与无头服务端 kivio up，数据保存在本机，无需注册账号。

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

- 自动探测并编排本机 10 款编码 CLI，支持导入原生会话与跨 CLI 派工
- 内置纯 Rust Agent 引擎，最高 32 路并发子代理，支持一问多模型对比
- 数字员工挂载 13 个消息平台，含可视化自动化画布与定时任务
- 桌面辅助工具：四重翻译模式、截图 OCR、Lens 视觉问答

## 适用场景

- 在同一工作台切换调用本机已装的多个编码 CLI 并审查代码差异
- 通过 IM 平台接入数字员工处理消息并远程审批
- 用自动化画布串联触发器、Bot 节点与 HTTP 命令做定时任务
- 热键呼出截图 OCR 翻译与屏幕视觉问答

## 场景标签

`编码 Agent` `OCR` `工作流自动化` · 领域:效率与自动化

## 证据(README 行号)

> L20: 不必替换本机已装好的 Claude Code、Codex 或 Antigravity——Kivio 用一个 **~33 MiB** 的原生桌面应用（亦支持无头服务端 `kivio up`），把 **10+ 本地编码 CLI 调度与
> L42: - **支持 10 款外部 CLI 代理** — 自动探测本机 `Claude Code`、`Codex CLI`、`Antigravity`、`Gemini CLI`、`OpenCode`、`Grok CLI`、`Kimi CL
> L49: 除编排外部 CLI 代理外，Kivio 内置自研纯 Rust 引擎 `kivio-agent-sdk`。直接使用 API Key、中转服务或本地模型（Ollama / vLLM / LM Studio）时，内置运行时的工具循环与最

## 星数曲线

```mermaid
xychart-beta
    title "kivio-app/kivio 星数(近 15 点)"
    x-axis ["2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24"]
    y-axis "stars" 610 --> 706
    line [618, 642, 644, 651, 657, 672, 679, 688, 697, 698, 693, 694, 693, 692, 693]
```

2026-12-09 618 → 2026-12-24 693（+75）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-21 · 置信度 high · 依据 README sha `d3e4008103dc` · [字段定义](../../DATASET.md)*
