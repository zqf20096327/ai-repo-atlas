# codewhale-hq/Codewhale

⭐ 41,318 · Rust · MIT · 推送 2026-12-25 · [GitHub](https://github.com/codewhale-hq/Codewhale) · [官网](https://codewhale.net/) · 个人维护 · 中文 README

**给开发者的开源 Rust 终端/桌面编码 agent，任意模型可接**

用 Rust 编写的开源编码 agent，提供桌面应用与终端两种形态，共享同一引擎。它支持接入任意模型（50+ 内置 provider 与 OpenAI 兼容端点），可将任务拆给子 agent 与 Fleets，并记录 receipts 供回滚与还原。权限分级（Ask→Full Access）配合 macOS Seatbelt / Linux bubblewrap 的 OS 沙箱限制命令可读路径。提供 exec 无头运行、本地 web 客户端、GitHub PR review、HTTP Runtime API 与 ACP 等多种入口。API key 留在本地，聚合遥测默认开启、可通过配置关闭。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 动量与使用信号

- 维护:`active` — 距上次 push 0.7 天,年发版 100,209 位贡献者
- 涨星:近 1 天 **+1**(自 20261016 起算)
- 安装:npm 包 `codewhale` 月下载 23,668
- 平台:WINDOWS / MACOS / LINUX / ANDROID · 协议:OPENAI-API / MCP / OLLAMA

## 能力要点

- 50+ 内置 provider 与本地运行时（Ollama/vLLM/SGLang），支持 /model 会话内切换
- Receipts 记录变更文件、命令、MCP 调用等，/undo 与 /restore 支持回滚
- OS 沙箱（Seatbelt/bubblewrap）隔离命令执行，屏蔽凭证路径
- 读 AGENTS.md，可导入 CLAUDE.md/.cursorrules 与 Claude Code 设置

## 适用场景

- 在终端用自选模型（含本地模型）完成修测试、改代码等编码任务
- 用 codewhale exec 在脚本和 CI 中无头运行单个任务
- 通过 MCP 服务器、插件与 hooks 扩展 agent 能力
- 用沙箱权限模式约束 agent 的命令执行与文件编辑

## 场景标签

`编码 Agent` `多智能体` `代码审查` · 领域:Agent 开发

## 证据(README 行号)

> L3: **Codewhale is an open-source coding agent, written in Rust, that you can use in a desktop app or in your terminal. 
> L85: - **50+ built-in providers and local models:** Anthropic, OpenAI, DeepSeek
> L89:  Ollama, vLLM, or SGLang. Switch models mid-session with `/model`, route

## 星数曲线

```mermaid
xychart-beta
    title "codewhale-hq/Codewhale 星数(近 27 点)"
    x-axis ["2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26"]
    y-axis "stars" 41198 --> 41330
    line [41218, 41217, 41219, 41220, 41224, 41217, 41209, 41211, 41216, 41218, 41222, 41232, 41240, 41244, 41251, 41253, 41258, 41268, 41271, 41274, 41282, 41295, 41301, 41312, 41313, 41319, 41318]
```

2026-11-27 41,218 → 2026-12-26 41,318（+100）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-15 · 置信度 high · 依据 README sha `01f4e8694869` · [字段定义](../../DATASET.md)*
