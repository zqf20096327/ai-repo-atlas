# AbdoKnbGit/tau

⭐ 436 · TypeScript · 推送 2026-12-04 · [GitHub](https://github.com/AbdoKnbGit/tau) · 个人维护

**面向开发者的终端自适应编码 agent，多 provider 直连**

Tau 是运行在终端的编码 agent（harness），npm 安装、`tau` 命令启动，内置完整 agent 循环（工具、skills、子代理、MCP 服务器、hooks、LSP）。30 个 provider 各有原生适配器直连各自 API，无代理转发。提供基于独立 shadow git 仓库的快照回滚、持久 Python 内核单回合批量执行、终端 Mermaid 绘图、Chrome 浏览器自动化、QR 配对的手机远程控制与共享会话、GitHub 自动化、子代理模型按 provider 配置及故障回退。需 Node.js 20.19+（推荐 24 LTS）、Git、Bash。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `none` | — |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 30 个 provider 原生适配器，直连 API 无代理
- 快照/时间旅行基于独立 shadow git 仓库
- 持久 Python 内核单回合运行工作流
- QR 配对手机远程控制与团队共享会话链接

## 适用场景

- 在终端用自然语言驱动多 provider 模型完成编码任务
- agent 破坏文件后用快照恢复到之前状态
- 多子代理并行检索代码库并各自指定模型
- 用手机远程查看并批准本机运行的 agent 会话

## 场景标签

`编码 Agent` `浏览器自动化` · 领域:效率与自动化

## 证据(README 行号)

> L11: Tau is an adaptive coding harness that is simple to use. It costs less to run, gives you higher quality output, and
> L61: 30 providers with native adapters. Not a routing layer, not a translation proxy. Each provider speaks its own API t
> L65: Everything a full agent loop needs is built in: tools, skills, subagents, MCP servers, LSP and hooks. It all works 

## 星数曲线

```mermaid
xychart-beta
    title "AbdoKnbGit/tau 星数(近 14 点)"
    x-axis ["2026-11-02", "2026-11-06", "2026-11-08", "2026-11-10", "2026-11-11", "2026-11-14", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-23", "2026-11-29", "2026-11-30", "2026-12-03", "2026-12-05"]
    y-axis "stars" 418 --> 437
    line [423, 419, 425, 427, 428, 429, 430, 432, 431, 432, 433, 434, 435, 436]
```

2026-11-02 423 → 2026-12-05 436（+13）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-02 · 置信度 high · 依据 README sha `4a015aeb4a84` · [字段定义](../../DATASET.md)*
