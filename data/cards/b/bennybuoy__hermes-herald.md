# bennybuoy/hermes-herald

⭐ 19 · Python · MIT · 推送 2026-11-29 · [GitHub](https://github.com/bennybuoy/hermes-herald) · 个人维护

**让多个 Hermes Agent 配置相互派发任务与调用模型的插件**

Hermes Agent 的跨配置多智能体派发插件，提供三类能力：向具名 Hermes 配置提问或并行派发独立任务、为子代理指定精确 provider/model 对、以及无代理循环的轻量推理通道（分类、抽取、翻译、评分、JSON 生成）。完整委托工作流要求 plugins.isolation: in_process，隔离宿主模式仅支持需轮询的实验性适配器；能力声明采用 fail-closed 策略。通过 hermes plugins install 或 git clone 安装。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 12 个工具：dispatch_chat/dispatch_agent/delegate_subagent/llm_call/llm_direct 等执行模式
- llm_call 与 llm_direct 支持多模态图像输入（PNG/JPEG/GIF/WebP，含大小与数量限制）
- 多路由模型目录发现与未注册模型直通（含 OpenRouter org/model 格式）
- SSE 自动回传完成事件、审批中继与按调用的子代理模型选择

## 适用场景

- 把代码审查、安全审查、文档审查并行派给不同专家配置
- 维持教学代理与课程专家代理之间的持续会话
- 用轻量推理通道做高吞吐分类而无需加载工具集
- 多台 Hermes 实例经 Tailscale 互联并各自保留环境与凭据

## 场景标签

`多智能体` · 领域:Agent 开发

## 证据(README 行号)

> L14: Hermes Herald turns one Hermes Agent into a **conductor of specialist agents and models**. It adds three capabiliti
> L19: |**🔀 A model switchboard for subagents**|Launch a local child through the public lifecycle with an exact provider/m
> L91: Herald is not a replacement for Hermes profiles or provider configuration. It is the **control plane between them**

## 星数曲线

```mermaid
xychart-beta
    title "bennybuoy/hermes-herald 星数(近 5 点)"
    x-axis ["2026-12-03", "2026-12-05", "2026-12-12", "2026-12-30", "2027-01-01"]
    y-axis "stars" 15 --> 20
    line [16, 17, 18, 19, 19]
```

2026-12-03 16 → 2027-01-01 19（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 high · 依据 README sha `457e4cb3a62b` · [字段定义](../../DATASET.md)*
