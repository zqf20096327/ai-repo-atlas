# gr-ant/Topwater

⭐ 3 · C# · MIT · 推送 2026-12-08 · [GitHub](https://github.com/gr-ant/Topwater) · [官网](https://gr-ant.github.io/Topwater/) · 个人维护

**为 LLM agent 提供单个 bash 工具的进程内模拟 Linux 沙箱**

Topwater 在应用程序进程内解释一个 Ubuntu 风格的 shell：内存文件系统、约 140 个程序、git 与文档转换命令，全部无容器运行，并施加时间/内存/磁盘/输出限制。开发者将函数、MCP 服务器与 HTTP API 注册为命令行程序，模型通过唯一的 bash 工具以 help/--help 发现并调用它们。提供 .NET、Python、TypeScript 三种实现，共用约 2,000 条用例语料；附 CLI、MCP 服务器、快照/录制/回放机制。默认无网络，curl/wget 需按白名单策略放行。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 一个 bash 工具承载全部工具调用，模型经 help 与 --help 发现程序
- 进程内内存沙箱，默认无网络，凭据对模型隐藏
- 函数/MCP 服务器/HTTP API 注册为命令行程序，可管道组合
- .NET/Python/TypeScript 三实现共享约 2,000 条 Ubuntu 用例语料，支持快照、录制与回放

## 适用场景

- 给 agent 提供沙箱化 shell 而不开放真实主机
- 把自有函数与 API 暴露为模型可发现、可管道组合的命令
- 用录制回放做 agent 会话的回归测试
- 在 Claude Desktop/Cursor 等 MCP 客户端中零代码接入 bash 工具

## 场景标签

`Agent 框架` · 领域:Agent 开发

## 证据(README 行号)

> L3:  A simulated Linux shell for LLM agents: one <code>bash</code> tool, running inside your application, with no
> L16: Topwater gives a model the interface it knows best, a bash prompt on Ubuntu, without giving it a computer. The shel
> L52: - **Framework adapters** for Microsoft.Extensions.AI, Semantic Kernel, LangChain, LlamaIndex, the OpenAI Agents SDK

## 星数曲线

```mermaid
xychart-beta
    title "gr-ant/Topwater 星数(近 2 点)"
    x-axis ["2026-11-29", "2026-12-12"]
    y-axis "stars" 2 --> 4
    line [3, 3]
```

2026-11-29 3 → 2026-12-12 3（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-29 · 置信度 high · 依据 README sha `27ce69476af3` · [字段定义](../../DATASET.md)*
