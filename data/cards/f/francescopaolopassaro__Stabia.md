# francescopaolopassaro/Stabia

⭐ 4 · Rust · MIT · 推送 2026-12-31 · [GitHub](https://github.com/francescopaolopassaro/Stabia) · 个人维护

**本地优先的多模型群集编码 agent，数据不出机器**

Rust 编写的终端编码 agent，核心机制是任务分流：风险判定、任务路由等决策由本机小型非生成模型完成（作者自测 14 ms/次，6 条样例命令对 5 条，声明仅作提示不作守卫）；计划/构建/审查由用户指定的多个 provider 与模型分角色承担。内置 DesireeIA 本地推理引擎（Windows/Linux x64 随包，macOS 不随包），支持 GGUF 模型进程内运行、CoALA 分层记忆、编排/群集/团队协作、浏览器控制、MCP 与个人数据掩码。npm 或 cargo 安装。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 本地决策模型承担风险判定与任务路由，进程数据不出本机
- DesireeIA 引擎进程内运行 GGUF 模型（CUDA 或 CPU），支持投机解码与多 NVIDIA GPU 共享
- 编排、群集、团队三种多 agent 协作模式，每角色可指定 provider 与模型
- 欧洲标识符（IBAN、税号等）校验位验证并在云端调用前掩码

## 适用场景

- 无 API key 时用 Free Router 或本地 GGUF 模型跑编码任务
- 让 planner/builder/reviewer/tester 各用不同模型协作完成开发任务
- 在离线或隐私敏感环境中进行代码修复与测试
- 通过 OTLP/HTTP 将 agent 运行上报给 Microsoft Agent 365

## 场景标签

`编码 Agent` `多智能体` `推理引擎` · 领域:Agent 开发

## 证据(README 行号)

> L3: ### The coding agent that thinks on your machine, works as a swarm, and keeps your data yours.
> L73: Most agents send every thought to one remote model. Stabia splits the work:
> L201: Anthropic, OpenAI, OpenRouter, Gemini, DeepSeek, Groq, Mistral, any OpenAI-compatible server, Ollama, **GGUF in-pr

## 星数曲线

```mermaid
xychart-beta
    title "francescopaolopassaro/Stabia 星数(近 3 点)"
    x-axis ["2026-12-30", "2026-12-31", "2027-01-02"]
    y-axis "stars" 2 --> 5
    line [3, 4, 4]
```

2026-12-30 3 → 2027-01-02 4（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-30 · 置信度 high · 依据 README sha `6c56831838ef` · [字段定义](../../DATASET.md)*
