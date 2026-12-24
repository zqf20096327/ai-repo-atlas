# SoftwareLogico/sot-cli

⭐ 40 · Python · MIT · 推送 2026-12-23 · [GitHub](https://github.com/SoftwareLogico/sot-cli) · [官网](https://www.linkedin.com/in/ramsesisaid) · 个人维护

**面向开发者的本地多提供商终端 AI 编码代理 CLI**

sot-cli 是一个本地运行的 Python CLI 终端 AI 助手，围绕 Source of Truth (SoT) 架构组织：将持久对话历史与临时文件状态分离，模型每轮从磁盘读取最新文件，README 称以此降低 token 成本与迭代次数。提供 31 个内置工具（含 shell、正则代码搜索、批量文件编辑、15 个浏览器自动化工具，基于 browser-use），支持 MCP 扩展、JIT 异步子代理的 Boss-Worker 编排，以及针对前缀匹配的原生提示缓存。通过 TOML 文件配置 OpenAI 兼容的 API 端点与密钥；不含框架性的规则文件、技能或上下文压缩机制。需 git clone 后用 pip 安装运行。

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

- SoT 方法：每轮从磁盘刷新文件状态，历史仅存元数据
- 31 个内置工具（含 15 个 browser-use 浏览器自动化工具）+ MCP 扩展
- JIT 异步子代理的 Boss-Worker 多代理编排与 IPC 汇报
- 兼容任何 OpenAI 兼容 API，支持运行时切换提供商

## 适用场景

- 在终端中让 AI 代理直接读写和编辑本地项目代码
- 通过子代理在后台执行多步骤试错类任务以控制上下文成本
- 用真实浏览器配置文件驱动网页自动化操作

## 场景标签

`编码 Agent` `多智能体` `浏览器自动化` · 领域:Agent 开发

## 证据(README 行号)

> L15: **A pragmatic, limitless, multi-provider terminal assistant built for developers who hate bloated frameworks.**
> L17: `sot-cli` is a limitlessly local Python CLI designed to unleash the true reasoning power of modern LLMs on your pro
> L130: sot-cli is compatible with any OpenAI‑compatible (OpenAI‑like) API. The following providers have been tested and v

## 星数曲线

```mermaid
xychart-beta
    title "SoftwareLogico/sot-cli 星数(近 2 点)"
    x-axis ["2026-11-25", "2026-12-24"]
    y-axis "stars" 39 --> 41
    line [40, 40]
```

2026-11-25 40 → 2026-12-24 40（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-23 · 置信度 high · 依据 README sha `b7b167b58034` · [字段定义](../../DATASET.md)*
