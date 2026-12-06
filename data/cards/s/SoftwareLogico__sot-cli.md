# SoftwareLogico/sot-cli

⭐ 40 · Python · MIT · 推送 2026-11-20 · [GitHub](https://github.com/SoftwareLogico/sot-cli) · [官网](https://www.linkedin.com/in/ramsesisaid) · 个人维护

**给开发者的单文件 Python 终端 AI Agent CLI，通过 SoT 方法降低 token 成本**

sot-cli 是一个本地运行的 Python 终端 AI Agent。核心机制为 Source of Truth (SoT) 方法：将对话永久历史与文件瞬时状态分离，模型每轮从磁盘读取最新文件内容，配合前缀匹配提示缓存降低长对话的 API 成本。提供 31 个内置工具（含 shell、正则代码搜索、多文件批量编辑、15 个浏览器自动化工具），支持 MCP 扩展；支持 Boss-Worker 模式的异步子 Agent 委托与单轮多工具批量调用。README 明确不内置 rules 文件、Skills、上下文压缩与斜杠命令。需 git clone 源码并以 Python 3.11+ pip 安装，通过 TOML 文件配置 provider 与 API key。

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

## 能力要点

- SoT 方法：永久历史与瞬时文件状态分离，上下文线性增长
- 31 个内置工具 + MCP 扩展，含 15 个浏览器自动化工具
- Boss-Worker 异步子 Agent 委托与单轮多工具批量编排
- 兼容任意 OpenAI 兼容 API，支持运行时切换多个 provider

## 适用场景

- 在终端里让 AI 直接读写文件、执行 shell 命令完成编码任务
- 用本地模型（LM Studio/Ollama）运行不受审查的离线 Agent
- 让主 Agent 把试错性工作委托给空上下文的子 Agent 执行
- 用真实浏览器 profile 让 Agent 完成网页自动化操作

## 场景标签

`编码 Agent` `多智能体` `浏览器自动化` · 领域:Agent 开发

## 证据(README 行号)

> L15: **A pragmatic, limitless, multi-provider terminal assistant built for developers who hate bloated frameworks.**
> L17: `sot-cli` is a limitlessly local Python CLI designed to unleash the true reasoning power of modern LLMs on your pro
> L26: - **🔧 Full Tools**: 31 built-in (incl. unrestricted shell, regex code search, batched multi-file surgical edits, 15

## 星数曲线

```mermaid
xychart-beta
    title "SoftwareLogico/sot-cli 星数(近 3 点)"
    x-axis ["2026-11-06", "2026-11-10", "2026-12-06"]
    y-axis "stars" 38 --> 41
    line [39, 40, 40]
```

2026-11-06 39 → 2026-12-06 40（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-06 · 置信度 high · 依据 README sha `b6aa8738d4dd` · [字段定义](../../DATASET.md)*
