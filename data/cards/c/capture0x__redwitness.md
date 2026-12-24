# capture0x/redwitness

⭐ 197 · Python · AGPL-3.0 · 推送 2026-12-23 · [GitHub](https://github.com/capture0x/redwitness) · [官网](https://github.com/capture0x/redwitness/releases/latest) · 个人维护

**面向 LLM 应用与 Agent 的 AI 渗透测试平台**

针对聊天机器人、RAG 管道和 AI Agent 的安全测试平台，覆盖提示注入、越狱、系统提示泄露、数据外泄、工具滥用、记忆投毒与 MCP 服务器审计等攻击面。内置 146 个测试探针并按 OWASP LLM Top 10 组织；每次运行需签署授权范围（scope），由 Governor 强制预算与目标限制；判定由独立的 judge 模型给出，且须经 k-of-n 重放确认并附逐字引用才标记为 verified。Docker Compose 部署，AGPL-3.0 许可，仅限合法授权使用。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `viral` | AGPL-3.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 146 个内置探针，覆盖 OWASP LLM Top 10 与 MITRE ATLAS 映射
- 签名 scope + Governor 强制每条请求的授权、时间窗与预算
- judge 模型逐字引用验证 + k-of-n 重放确认的可复现证据链
- 146 探针外支持 TXT/JSON/JSONL/CSV/YAML 自带 payload 与可选攻击模型改写

## 适用场景

- 上线前对自有的聊天机器人或 RAG 应用做红队测试
- 审计 Agent 可调用的 MCP 工具与 A2A 卡片是否存在投毒描述
- 生成面向客户的 PDF/Word 渗透测试报告与 OWASP 合规矩阵
- 验证防护栏（guardrail）上线后的实际防御效果

## 场景标签

`网络安全` · 领域:学习与行业

## 证据(README 行号)

> L5: Find prompt injection, jailbreaks, system prompt leaks, data exfiltration and tool abuse in chatbots, RAG pipelines 
> L67: RedWitness attacks the application around the model, not only the model: the system prompt, RAG documents, tools, a

## 星数曲线

```mermaid
xychart-beta
    title "capture0x/redwitness 星数(近 20 点)"
    x-axis ["2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-16", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24"]
    y-axis "stars" 0 --> 216
    line [7, 39, 74, 121, 136, 146, 148, 151, 159, 165, 168, 178, 179, 182, 184, 186, 188, 191, 194, 197]
```

2026-11-30 7 → 2026-12-24 197（+190）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 mid · 依据 README sha `d7a240dd15f2` · [字段定义](../../DATASET.md)*
