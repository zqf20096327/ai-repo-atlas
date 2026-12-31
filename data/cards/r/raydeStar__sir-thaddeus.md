# raydeStar/sir-thaddeus

⭐ 15 · C# · Apache-2.0 · 推送 2026-12-09 · [GitHub](https://github.com/raydeStar/sir-thaddeus) · [官网](https://github.com/raydeStar/sir-thaddeus/releases/latest) · 个人维护

**Windows 本地优先 AI 助手：给本地模型权限化工具与私有知识库**

面向 Windows 的开源本地优先 AI 助手与工作区：接入 LM Studio、Ollama 或任意 OpenAI 兼容 /v1 端点，为本地模型提供 MCP 工具（按 Off/Ask/Always 策略审批）、持久记忆、Markdown wiki、例程与每轮 trace；敏感操作在执行前暂停并展示工具与参数供批准，运行时仅绑定 127.0.0.1 并轮换 bearer token，工具执行经独立 MCP 进程边界。项目同时内置 agent-harness 基准协议，用固定模型对比有/无 harness 的可验证任务得分。提供 Windows x64 ZIP 发布包，仅支持 Windows 10/11。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- MCP 工具按 Off/Ask/Always 分组审批，Wiki 变更强制逐次批准
- 来源卡片展示标题、域名、片段并提供本地 trace 留痕
- 每轮 trace、审计事件、诊断与紧急停止机制
- 内置 agent-harness 基准：同一 1.2B 模型 4/20 raw → 15/20 harness

## 适用场景

- 在本地离线运行带工具调用的私人 AI 助手
- 对文件读取、联网搜索等敏感操作逐一审批
- 建立带修订与检索的本地 Markdown 知识库
- 在自己的机器上复现 agent harness 基准评测

## 场景标签

`AI 助手` `模型评测` · 领域:对话与助手

## 证据(README 行号)

> L49: **Sir Thaddeus is an open-source, local-first AI assistant and local LLM agent
> L52: give your model a private workspace: threaded chat, permissioned MCP tools,
> L64: Sir Thaddeus tests a specific claim: **a fixed small model can complete more useful everyday work when it is given 

## 星数曲线

```mermaid
xychart-beta
    title "raydeStar/sir-thaddeus 星数(近 2 点)"
    x-axis ["2026-12-01", "2026-12-31"]
    y-axis "stars" 14 --> 16
    line [15, 15]
```

2026-12-01 15 → 2026-12-31 15（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-29 · 置信度 high · 依据 README sha `8c70147b2d4c` · [字段定义](../../DATASET.md)*
