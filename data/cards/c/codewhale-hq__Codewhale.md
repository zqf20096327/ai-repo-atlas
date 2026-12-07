# codewhale-hq/Codewhale

⭐ 41,218 · Rust · MIT · 推送 2026-12-06 · [GitHub](https://github.com/codewhale-hq/Codewhale) · [官网](https://codewhale.net/) · 组织维护

**面向开发者的开源 Rust 终端编码 agent，支持任意模型与多 agent**

以 Rust 编写的编码 agent，提供终端交互、本地 web 客户端、HTTP Runtime API、ACP 编辑器接入与 headless CI 运行等入口，共享同一引擎。核心机制包括：50+ 内置 provider 与本地运行时接入（默认 DeepSeek，可切 Ollama/vLLM/SGLang）、会话回执与一键回滚/快照恢复、子 agent 与角色化 Fleets、MCP/技能/插件扩展，以及 macOS Seatbelt 与 Linux bubblewrap 的 OS 沙箱命令隔离和五级权限模式。预编译二进制覆盖三大平台，MIT 许可。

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

- 50+ 内置 provider 与本地运行时：Ollama、vLLM、SGLang 及任意 OpenAI 兼容端点
- 回执与回滚：/receipts 记录变更与调用，/undo、/restore 回退
- 子 agent、Fleets 与仓库级 workflows 编排
- OS 沙箱（Seatbelt/bubblewrap）与五级权限模式

## 适用场景

- 在终端用本地 Ollama 模型跑代码修改与测试任务
- 脚本与 CI 中以 headless 模式运行单次编码任务
- 通过 MCP/插件接入自有工具链并保留审批控制
- 对 GitHub PR 做咨询性审查

## 场景标签

`编码 Agent` `多智能体` · 领域:Agent 开发

## 证据(README 行号)

> L64: - **50+ built-in providers and local models:** Anthropic, OpenAI, DeepSeek
> L105: All entry points share one Rust engine (architecture).

## 星数曲线

```mermaid
xychart-beta
    title "codewhale-hq/Codewhale 星数(近 25 点)"
    x-axis ["2026-11-07", "2026-11-08", "2026-11-10", "2026-11-11", "2026-11-12", "2026-11-13", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07"]
    y-axis "stars" 41105 --> 41234
    line [41115, 41158, 41173, 41178, 41177, 41173, 41177, 41184, 41188, 41183, 41189, 41195, 41197, 41199, 41209, 41218, 41217, 41219, 41220, 41224, 41217, 41209, 41211, 41216, 41218]
```

2026-11-07 41,115 → 2026-12-07 41,218（+103）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-04 · 置信度 high · 依据 README sha `165862d0fe49` · [字段定义](../../DATASET.md)*
