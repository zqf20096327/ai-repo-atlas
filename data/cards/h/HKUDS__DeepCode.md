# HKUDS/DeepCode

⭐ 16,929 · Python · MIT · 推送 2026-12-15 · [GitHub](https://github.com/HKUDS/DeepCode) · [官网](http://arxiv.org/abs/2512.07921) · 组织维护 · 中文 README

**面向开发者的开源多智能体 Coding Agent 与本地服务**

DeepCode 是一个开源 Coding Agent，围绕本地后台服务提供 TUI、Web、Desktop 与 Headless 四种客户端，共享项目、会话、模型、Skills 与权限配置。核心机制包括：Goal 完成时自动运行确认的检查清单并可选独立审查者验证；压缩保留用户原话、Goal 卡住或超预算时自动停止；Goal 与会话状态由本地服务持久化，可在重启或换客户端后继续。模型通过 14 个内置 provider 模板接入，也支持自定义 OpenAI/Anthropic 兼容端点或本地模型。Desktop 暂无安装包，需从源码构建。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 动量与使用信号

- 维护:`active` — 距上次 push 3.8 天,年发版 12,33 位贡献者
- 涨星:近 1 天 **+9**(自 20261016 起算)
- 平台:— · 协议:OPENAI-API / MCP / OLLAMA

## 能力要点

- Goal 完成经检查清单运行与独立审查者证据验证
- TUI/Web/Desktop/Headless 四客户端共享同一本地服务与会话
- 支持 14 个内置 provider 模板及 OpenAI/Anthropic 兼容自定义端点
- MCP 客户端与服务器双角色，支持 stdio/SSE/Streamable HTTP

## 适用场景

- 让 agent 在真实仓库中完成修改并运行测试验证
- 长时任务跨终端与浏览器接力继续执行
- 在脚本或 CI 中以 headless 方式运行单轮任务或 Goal
- 将论文或技术文档转换为代码库

## 场景标签

`编码 Agent` `多智能体` `代码生成` · 领域:Agent 开发

## 证据(README 行号)

> L68: DeepCode is an open-source Coding Agent for real software engineering. Give it
> L105: - **One session, four clients.** Turns run in a local background service,
> L115: - **Any model.** Use any of 14 built-in providers, your own OpenAI- or

## 星数曲线

```mermaid
xychart-beta
    title "HKUDS/DeepCode 星数(近 25 点)"
    x-axis ["2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-16", "2026-12-17"]
    y-axis "stars" 16841 --> 16937
    line [16849, 16851, 16853, 16857, 16859, 16860, 16859, 16869, 16872, 16876, 16878, 16881, 16885, 16889, 16890, 16888, 16889, 16894, 16897, 16912, 16916, 16920, 16923, 16928, 16929]
```

2026-11-18 16,849 → 2026-12-17 16,929（+80）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-16 · 置信度 high · 依据 README sha `a12f086b6362` · [字段定义](../../DATASET.md)*
