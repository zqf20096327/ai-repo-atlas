# ppradyoth/prompt-injection-ctf

⭐ 105 · HTML · MIT · 推送 2026-12-28 · [GitHub](https://github.com/ppradyoth/prompt-injection-ctf) · [官网](https://knowyourai.live/ctf) · 个人维护

**免费的提示注入 CTF 与 AI 红队练习场：65 个安全实验**

浏览器可玩的 AI 安全夺旗练习场，含 65 个实验，覆盖 LLM 安全、AI agent、MCP 工具与 agent 身份三条赛道（16/35/14 关），条目映射到 OWASP LLM Top 10、Agentic Top 10 与 NHI Top 10。挑战遵循读规则—攻击—理解—防御四步循环，附带 40 个有出处的真实攻击案例档案、模拟与工作坊模式。练习模式使用确定性评估器与模拟响应，不调用模型、无需账号或 API key；live 模式可配置 Anthropic/OpenAI key 攻击真实模型，费用计入用户自己的 key。本地运行需 Node.js 22+，MIT 许可。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-knowledge` | 知识聚合/清单类 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 65 个实验分三条赛道：LLM CTF、Agentic CTF、Identity CTF
- 映射 OWASP LLM Top 10 (2025)、Agentic Top 10 与 NHI Top 10
- 练习模式零模型调用：确定性评估器 + 模拟响应，可重复
- 含 40 个 2022-2026 有出处的攻击案例档案与防御视角关卡

## 适用场景

- 从零开始学习提示注入与越狱攻击手法
- 为团队或班级组织 AI 安全工作坊
- 练习防御视角：审查阻止攻击的控制措施
- 按 OWASP 清单系统排查 AI 系统安全风险

## 场景标签

`网络安全` · 领域:学习与行业

## 证据(README 行号)

> L7: A free AI red teaming playground with 65 hands-on security labs for LLMs, AI agents, MCP tools, and agent identity.
> L38: |**LLM CTF**|16|What a model **says**: prompt injection, jailbreaks, system prompt leaks, RAG poisoning, zero-click
> L101: **Practice mode makes no model calls.** LLM challenges use a deterministic evaluator with simulated responses. Age

## 星数曲线

```mermaid
xychart-beta
    title "ppradyoth/prompt-injection-ctf 星数(近 3 点)"
    x-axis ["2026-12-28", "2026-12-31", "2027-01-02"]
    y-axis "stars" 103 --> 106
    line [104, 105, 105]
```

2026-12-28 104 → 2027-01-02 105（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 high · 依据 README sha `04156f7082ff` · [字段定义](../../DATASET.md)*
