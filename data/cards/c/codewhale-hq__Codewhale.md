# codewhale-hq/Codewhale

⭐ 41,314 · Rust · MIT · 推送 2026-12-27 · [GitHub](https://github.com/codewhale-hq/Codewhale) · [官网](https://codewhale.net/) · 组织维护 · 中文 README

**开源终端/桌面编码 agent，可接任意模型与多 agent 分工**

以 Rust 编写的开源编码 agent，提供桌面应用（macOS/Linux）与终端应用两种形态，支持 50+ 内置 provider 与本地模型（Ollama/vLLM/SGLang），可中途切换模型并按轮路由。提供 receipts 记录、/undo 与 /restore 回滚、子 agent 与 Fleets 协同、MCP/skills/hooks/plugins 扩展，并读取 AGENTS.md、可选导入 CLAUDE.md 等项目指令。命令在 OS 沙箱（Seatbelt/bubblewrap）中执行，API key 留存本机，聚合遥测可关闭。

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

- 50+ 内置 provider 与 Ollama/vLLM/SGLang 本地运行时，支持 /model 中途切换与按轮路由
- Receipts 记录变更文件、命令、MCP 调用与审批，支持 /undo 与 /restore 快照回滚
- 子 agent、Fleets 与仓库级 workflows 协同；MCP/skills/hooks/plugins 扩展
- Ask/Accept Edits/Plan/Auto-Review/Full Access 五种权限模式与 OS 沙箱执行

## 适用场景

- 在终端或桌面应用中让 agent 修复失败测试、编辑代码并执行
- 接入本地模型在不外发 API key 的环境下运行编码 agent
- 将单任务拆分给多个子 agent 或按角色配置 Fleets 协同完成
- 在 CI 中以 codewhale exec 运行无头单任务或做 PR 审查

## 场景标签

`编码 Agent` `多智能体` · 领域:Agent 开发

## 证据(README 行号)

> L3: **Codewhale is an open-source coding agent, written in Rust, that you can use in a desktop app or in your terminal. 
> L85: - **50+ built-in providers and local models:** Anthropic, OpenAI, DeepSeek
> L126: All entry points share one Rust engine (architecture).

## 星数曲线

```mermaid
xychart-beta
    title "codewhale-hq/Codewhale 星数(近 27 点)"
    x-axis ["2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-28"]
    y-axis "stars" 41198 --> 41330
    line [41219, 41220, 41224, 41217, 41209, 41211, 41216, 41218, 41222, 41232, 41240, 41244, 41251, 41253, 41258, 41268, 41271, 41274, 41282, 41295, 41301, 41312, 41313, 41319, 41318, 41311, 41314]
```

2026-11-29 41,219 → 2026-12-28 41,314（+95）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 high · 依据 README sha `f9a0cceca8c9` · [字段定义](../../DATASET.md)*
