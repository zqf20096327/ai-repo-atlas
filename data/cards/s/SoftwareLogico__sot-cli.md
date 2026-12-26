# SoftwareLogico/sot-cli

⭐ 40 · Python · MIT · 推送 2026-12-25 · [GitHub](https://github.com/SoftwareLogico/sot-cli) · [官网](https://www.linkedin.com/in/ramsesisaid) · 个人维护

**面向开发者的本地终端 AI agent CLI，含 SoT 记忆架构与多 agent 编排**

Python 编写的终端 AI 助手/agent 工具，围绕 Source of Truth（SoT）方法组织上下文：永久历史仅存对话与工具元数据，文件最新状态单独维护并注入 payload 底部以利用前缀匹配 prompt 缓存。内置 31 个工具（含 unrestricted shell、regex 代码搜索、15 个浏览器自动化工具）并支持 MCP 扩展；支持 Boss-Worker 异步子 agent 委托。通过 OpenAI 兼容 API 接入多家 provider，本地或远程均可。安装方式为 git clone 后 pip install -e，首次运行走向导或手动编辑 TOML 配置。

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

- SoT 方法：每轮从磁盘读取最新文件，历史只存元数据以降低 token 成本
- Boss-Worker 异步多 agent 编排，子 agent 以空上下文运行并经 IPC 回报
- 31 个内置工具 + MCP 扩展，含 15 个浏览器自动化工具（基于 browser-use）
- 兼容任意 OpenAI-compatible API，支持运行时切换 provider

## 适用场景

- 在终端中让 agent 直接读写文件、执行 shell/Python 脚本完成开发任务
- 用子 agent 在后台跑试错型任务，主 agent 保持干净上下文
- 通过浏览器自动化工具让 agent 操作网页（含 SPA）
- 接入本地 LM Studio/Ollama 降低 API 开销

## 场景标签

`编码 Agent` `多智能体` `浏览器自动化` · 领域:Agent 开发

## 证据(README 行号)

> L17: `sot-cli` is a limitlessly local Python CLI designed to unleash the true reasoning power of modern LLMs on your pro
> L26: - **🔧 Full Tools**: 31 built-in (incl. unrestricted shell, regex code search, batched multi-file surgical edits, 15
> L130: sot-cli is compatible with any OpenAI‑compatible (OpenAI‑like) API. The following providers have been tested and v

## 星数曲线

```mermaid
xychart-beta
    title "SoftwareLogico/sot-cli 星数(近 2 点)"
    x-axis ["2026-11-27", "2026-12-26"]
    y-axis "stars" 39 --> 41
    line [40, 40]
```

2026-11-27 40 → 2026-12-26 40（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-24 · 置信度 high · 依据 README sha `d780ce567a22` · [字段定义](../../DATASET.md)*
