# sergioparadiso/GodGPT-2.0

⭐ 10 · Python · MIT · 推送 2026-12-29 · [GitHub](https://github.com/sergioparadiso/GodGPT-2.0) · 个人维护

**让本地小模型组成多 agent 团队写代码的编码代理**

一个完全本地运行的 AI 编码 agent：为模型提供文件工具、shell、错误恢复与记忆，并可把任务拆分给多级 worker swarm。核心机制是运行时修复小模型的错误输出（如残缺 JSON），swarm 模式让委派成为默认，另有无人值守模式。要求 Python 3.10+，无 pip 依赖、无遥测；支持 Ollama/LM Studio/vLLM 等 OpenAI 兼容端点，附 VS Code 扩展客户端与手机浏览器访问。README 自述为个人项目，存在未修复问题，基准为 20 项任务的 Python pass/fail 测试。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 运行中修复小模型的错误命令与残缺 JSON 输出
- 单 agent 拆分任务至三级 worker swarm，含无人值守模式
- 零依赖纯 Python 3.10+，完全本地运行，无遥测
- 附 VS Code 扩展与手机浏览器（SSE 流式）客户端

## 适用场景

- 在本地用免费小模型完成修测试、写代码等编码任务
- 让多个便宜模型分工执行拆解后的编码任务
- 不想把代码发到云端、要求全离线工作流

## 场景标签

`编码 Agent` `多智能体` · 领域:Agent 开发

## 证据(README 行号)

> L7: **An AI coding agent that turns any model into a team.**
> L27: **Nothing leaves your machine. Nothing to install** — plain Python 3.10+,
> L34: GodGPT2 agent architecture: interfaces drive the Agent loop, which holds Ctx, calls a Provider and runs Registry to

## 星数曲线

```mermaid
xychart-beta
    title "sergioparadiso/GodGPT-2.0 星数(近 5 点)"
    x-axis ["2026-12-19", "2026-12-20", "2026-12-23", "2026-12-30", "2027-01-02"]
    y-axis "stars" 4 --> 11
    line [5, 8, 10, 9, 9]
```

2026-12-19 5 → 2027-01-02 9（+4）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 mid · 依据 README sha `a6096c6be421` · [字段定义](../../DATASET.md)*
