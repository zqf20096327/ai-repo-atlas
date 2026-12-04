# MythicAgents/sage

⭐ 56 · Python · GPL-3.0 · 推送 2026-12-02 · [GitHub](https://github.com/MythicAgents/sage) · 组织维护

**运行在 Mythic C2 内的 AI 操作代理，按审批执行渗透测试任务**

以 Mythic 容器形式安装的聊天型 AI 代理：读取 Mythic 操作的回调、任务、凭据、文件与 BloodHound 攻击图，以对话模式回答问题，或在监督模式下提出具体 Mythic 任务并在操作者批准后执行；实验性 auto 模式面向 GOAD 实验室目标自主推进。内部为 Supervisor 加六个专家代理的 LangGraph 图，提示词以 markdown 外置可编辑；用持久化的 Engagement State Ledger 在模型上下文之外记录带证明封套的已验证战果。仅在授权环境使用，生产环境行为被声明为尚未充分验证。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `viral` | GPL-3.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- Supervisor + 六专家的 LangGraph 代理图，提示词外置为可编辑 markdown
- 监督模式逐操作审批卡（Accept/Reject/Respond），auto 模式仅经 GOAD 验证
- Engagement State Ledger 持久化战果状态，证明封套含 sha256 哈希
- LLM 判断与确定性执行/验证分离，借鉴 LLM+P 等论文

## 适用场景

- 红队作业中用自然语言查询当前 Mythic 操作状态与攻击路径
- 监督模式下让代理起草并逐步执行 Mythic 任务
- GOAD/CTF 实验室中配置目标让 auto 模式端到端推进

## 场景标签

`聊天机器人` `网络安全` · 领域:对话与助手

## 证据(README 行号)

> L5: **Sage is an AI operator that lives inside your C2 and works under your direction.** It reads your live Mythic
> L14: function outside one. It gives operators an AI/LangGraph interface to Mythic through its API: it can drive the
> L19: Sage is built for supervised, operator-approved work in Mythic. **Conversation** mode reads and answers;

## 星数曲线

```mermaid
xychart-beta
    title "MythicAgents/sage 星数(近 15 点)"
    x-axis ["2026-11-01", "2026-11-02", "2026-11-06", "2026-11-08", "2026-11-10", "2026-11-11", "2026-11-12", "2026-11-14", "2026-11-16", "2026-11-21", "2026-11-23", "2026-11-26", "2026-11-30", "2026-12-02", "2026-12-04"]
    y-axis "stars" 27 --> 58
    line [33, 34, 29, 36, 39, 45, 48, 49, 50, 51, 52, 53, 54, 55, 56]
```

2026-11-01 33 → 2026-12-04 56（+23）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-30 · 置信度 mid · 依据 README sha `0e08ced918d5` · [字段定义](../../DATASET.md)*
