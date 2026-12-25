# AbdoKnbGit/tau

⭐ 437 · TypeScript · 推送 2026-12-24 · [GitHub](https://github.com/AbdoKnbGit/tau) · 个人维护

**面向开发者的自适应编码 Agent CLI，内置 30 家模型适配**

Tau 是终端中运行的编码 Agent harness：内置完整的 agent 循环（工具、技能、子代理、MCP、LSP、hooks），通过 30 个原生适配器直连各家 provider API，无代理层。提供多会话编排、终端内渲染（Mermaid/LaTeX/图表/图片）、快照与 /rewind 回溯、对话导航器、内置免费 web 搜索、持久 Python kernel 批处理数据，以及手机远程控制与共享会话。通过 npm 安装，需 Node.js 24 LTS（兼容 20.19+/22.12+）、Git、Bash 与 gh。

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

- 30 个 provider 原生适配器，直连各家 API 非路由代理
- --orchestrate 多会话编排，各 worker 独立目录/provider/模型
- 影子 git 快照与 /rewind 会话内回溯（代码/对话可分别还原）
- 持久 Python kernel 将批量数据处理压缩为单轮执行

## 适用场景

- 在终端中用多个 provider 驱动编码 agent 完成开发任务
- 用一个编排会话把任务分派给多个并行 worker 会话
- 通过手机扫码远程查看并批准机器上的 agent 会话
- 对多文件/CSV 数据做单轮 Python 批处理以减少上下文消耗

## 场景标签

`编码 Agent` `多智能体` · 领域:Agent 开发

## 证据(README 行号)

> L11: Tau is an adaptive coding harness that is simple to use. It costs less to run, gives you higher quality output, and
> L63: Everything a full agent loop needs is built in: tools, skills, subagents, MCP servers, LSP and hooks. It all works 
> L71: Start one session with `tau --orchestrate` and it hands the real work to other Tau sessions on your machine: each w

## 星数曲线

```mermaid
xychart-beta
    title "AbdoKnbGit/tau 星数(近 10 点)"
    x-axis ["2026-11-26", "2026-11-29", "2026-11-30", "2026-12-03", "2026-12-05", "2026-12-07", "2026-12-16", "2026-12-20", "2026-12-24", "2026-12-25"]
    y-axis "stars" 431 --> 440
    line [432, 433, 434, 435, 436, 437, 438, 439, 437, 437]
```

2026-11-26 432 → 2026-12-25 437（+5）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-22 · 置信度 high · 依据 README sha `021b28409f13` · [字段定义](../../DATASET.md)*
