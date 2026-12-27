# kivio-app/kivio

⭐ 695 · Rust · MIT · 推送 2026-12-26 · [GitHub](https://github.com/kivio-app/kivio) · [官网](https://kivio-desktop.xyz) · 组织维护 · 中文 README

**为已有编码 CLI 提供统一桌面工作台的本地编排应用**

基于 Tauri/Rust 的本地桌面应用，把本机已装的多个编码 CLI（Claude Code、Codex、OpenCode 等 10 款）收进同一工作台，提供切换调用、代码差异审查、跨代理派工与 Git Worktree 隔离；另含自研纯 Rust Agent 引擎（支持 API Key、中转或本地模型，最高 32 路并发子代理）、数字员工（Bots）与 13 平台消息渠道接入、类 n8n 可视化自动化画布，以及翻译/截图 OCR/Lens 视觉问答等可选辅助工具。数据保存在本机，无需注册账号；提供 macOS/Windows 安装包与无头服务端模式。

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

- 自动探测并统一调度本机 10 款编码 CLI，支持导入原生会话续聊
- 独立环境接入第三方供应商，不修改 ~/.claude、~/.codex 等原生配置
- 内置纯 Rust Agent 引擎，支持 Ollama/vLLM/LM Studio 本地模型与 32 路并发子代理
- 数字员工挂载 13 个消息平台，附可视化自动化画布与定时任务

## 适用场景

- 在同一个界面切换和审查多个编码 CLI 的工作结果
- 让不同 CLI 代理互相派工协作并隔离各自的代码改动
- 把带记忆的数字员工接入飞书、微信、Telegram 等消息渠道
- 用截图翻译和 Lens 视觉问答处理屏幕上的内容

## 场景标签

`编码 Agent` `多智能体` `工作流自动化` `OCR` · 领域:Agent 开发

## 证据(README 行号)

> L20: 不必替换本机已装好的 Claude Code、Codex 或 Antigravity——Kivio 用一个 **~33 MiB** 的原生桌面应用（亦支持无头服务端 `kivio up`），把 **10+ 本地编码 CLI 调度与
> L42: - **支持 10 款外部 CLI 代理** — 自动探测本机 `Claude Code`、`Codex CLI`、`Antigravity`、`Gemini CLI`、`OpenCode`、`Grok CLI`、`Kimi CL
> L49: 除编排外部 CLI 代理外，Kivio 内置自研纯 Rust 引擎 `kivio-agent-sdk`。直接使用 API Key、中转服务或本地模型（Ollama / vLLM / LM Studio）时，内置运行时的工具循环与最

## 星数曲线

```mermaid
xychart-beta
    title "kivio-app/kivio 星数(近 17 点)"
    x-axis ["2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-26", "2026-12-27"]
    y-axis "stars" 610 --> 706
    line [618, 642, 644, 651, 657, 672, 679, 688, 697, 698, 693, 694, 693, 692, 693, 695, 695]
```

2026-12-09 618 → 2026-12-27 695（+77）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 high · 依据 README sha `7f5efc7efd9a` · [字段定义](../../DATASET.md)*
