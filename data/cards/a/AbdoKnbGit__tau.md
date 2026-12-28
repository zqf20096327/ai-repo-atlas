# AbdoKnbGit/tau

⭐ 436 · TypeScript · 推送 2026-12-26 · [GitHub](https://github.com/AbdoKnbGit/tau) · 个人维护

**终端编码 agent 工具：内置 30 家模型接入与完整 agent 循环**

以 npm 安装的终端编码 harness：为 30 家模型服务商提供原生 API 适配器（非路由代理），内置工具、技能、子 agent、MCP、LSP 与 hooks 构成的完整 agent 循环，支持多会话编排、快照回滚、会话内回退、终端渲染（Mermaid/LaTeX/图表）、免配置网页搜索与手机远程协作。要求 Node.js 24 LTS（或 20.19+/22.12+）、Git、Bash；可选 Go 编译原生辅助组件。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `none` | — |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 30 家 provider 原生适配器，直连各 provider API
- --orchestrate 多会话编排，各 worker 可用不同 provider/模型
- shadow git 快照与 /rewind 会话内回退
- 持久 Python 内核，将多文件工作流压缩为单轮执行

## 适用场景

- 在终端用统一 CLI 接入多家模型服务商做编码任务
- 让多个 agent 会话并行分工并集中监控
- agent 改坏代码后通过快照或回退恢复状态
- 通过手机远程查看和推进本机 agent 会话

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L11: Tau is an adaptive coding harness that is simple to use. It costs less to run, gives you higher quality output, and
> L63: Everything a full agent loop needs is built in: tools, skills, subagents, MCP servers, LSP and hooks. It all works 
> L71: Start one session with `tau --orchestrate` and it hands the real work to other Tau sessions on your machine: each w

## 星数曲线

```mermaid
xychart-beta
    title "AbdoKnbGit/tau 星数(近 10 点)"
    x-axis ["2026-11-29", "2026-11-30", "2026-12-03", "2026-12-05", "2026-12-07", "2026-12-16", "2026-12-20", "2026-12-24", "2026-12-27", "2026-12-28"]
    y-axis "stars" 432 --> 440
    line [433, 434, 435, 436, 437, 438, 439, 437, 436, 436]
```

2026-11-29 433 → 2026-12-28 436（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 high · 依据 README sha `5e300df2ef78` · [字段定义](../../DATASET.md)*
