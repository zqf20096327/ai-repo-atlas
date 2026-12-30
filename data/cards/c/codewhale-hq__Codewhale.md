# codewhale-hq/Codewhale

⭐ 41,315 · Rust · MIT · 推送 2026-12-29 · [GitHub](https://github.com/codewhale-hq/Codewhale) · [官网](https://codewhale.net/) · 个人维护 · 中文 README

**开源终端/桌面编码 agent，可接托管或本地模型并分派多 agent**

用 Rust 编写的开源编码 agent，提供桌面应用（macOS/Linux）与终端应用（macOS/Linux/Windows）。用户通过 API key 或本地运行时连接模型提供方，可将任务拆分给 sub-agent 与 Fleets，并审批每步操作。机制包括五级权限模式、macOS/Linux OS 沙箱、变更回执与回滚、MCP/技能/插件挂载、`AGENTS.md` 自动读取及 Claude Code 配置导入。提供 headless 执行、本地 web 客户端、GitHub PR 审查、HTTP Runtime API 与 ACP 等入口，MIT 许可。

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

- 多 provider 接入：Anthropic、OpenAI、DeepSeek、OpenRouter 等及 Ollama/vLLM/SGLang 本地运行时
- 变更回执 `/receipts` 与回滚 `/undo` 记录文件、命令与 MCP 调用
- Ask/Accept Edits/Plan/Auto-Review/Full Access 五级权限模式，配 macOS Seatbelt 与 Linux bubblewrap 沙箱
- sub-agent、Fleets 与仓库内 workflows，共享一个 Rust 引擎

## 适用场景

- 在终端或桌面里让 agent 修复失败测试并审查其改动
- 通过 Ollama 等本地运行时离线运行编码 agent
- 在 CI 脚本中用 headless 模式执行单次编码任务
- 对 GitHub PR 做自动化审查

## 场景标签

`编码 Agent` `多智能体` `代码审查` · 领域:Agent 开发

## 证据(README 行号)

> L3: **Codewhale is an open-source coding agent, written in Rust, that you can use in a desktop app or in your terminal. 
> L99: - **Providers and local models:** Anthropic, OpenAI, DeepSeek
> L142: All entry points share one Rust engine (architecture).

## 星数曲线

```mermaid
xychart-beta
    title "codewhale-hq/Codewhale 星数(近 27 点)"
    x-axis ["2026-12-01", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-30"]
    y-axis "stars" 41198 --> 41330
    line [41220, 41224, 41217, 41209, 41211, 41216, 41218, 41222, 41232, 41240, 41244, 41251, 41253, 41258, 41268, 41271, 41274, 41282, 41295, 41301, 41312, 41313, 41319, 41318, 41311, 41314, 41315]
```

2026-12-01 41,220 → 2026-12-30 41,315（+95）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-30 · 置信度 high · 依据 README sha `dfdce3e183ca` · [字段定义](../../DATASET.md)*
