# capture0x/redwitness

⭐ 136 · Python · AGPL-3.0 · 推送 2026-12-04 · [GitHub](https://github.com/capture0x/redwitness) · 个人维护

**面向 LLM 应用的渗透测试平台：检测注入、越狱与数据泄露**

自托管的安全测试平台，针对聊天机器人、RAG 管道与 AI agent 发送测试消息，检测直接/间接提示注入、越狱、系统提示泄露、敏感数据外泄、工具滥用、向量库暴露及 MCP 服务器投毒等 15 类攻击。每次扫描在签名授权范围内运行，判定由独立 judge 模型给出且须引用原文，再经 k-of-n 重放确认后标记为 verified。内置 146 个探针，结果映射到 OWASP LLM Top 10、MITRE ATLAS 与 NIST AI RMF，输出 PDF/Word/CSV 报告。需 Docker Compose 运行，judge 模型需要 Anthropic/OpenAI 或兼容 API key，也提供无 key 的 demo 模式。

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

- 签名 scope 与 Governor 限制每个请求的测试范围
- judge 判定须引用原文，k-of-n 重放确认后报告 verified 发现
- 内置 146 个探针，覆盖 OWASP LLM Top 10 及 11 个高级场景
- MCP 服务器审计：默认只读，可选择性启用无害探针动态测试

## 适用场景

- 上线前对自有聊天机器人或 RAG 应用做授权红队测试
- 审计 MCP 服务器的工具描述投毒与密钥暴露
- 生成可交付客户的安全测试 PDF/Word 报告
- 验证防护栏（guardrail）的实际效果评分

## 场景标签

`网络安全` `模型评测` · 领域:评测与运维

## 证据(README 行号)

> L3:  AI penetration testing platform for LLM applications
> L6: Every test runs inside a signed authorization scope, and every finding is proven with verbatim evidence, confirmed b
> L85: Most AI pentest tools tell you what the model said. RedWitness tells you **whether you can believe it** and **prove

## 星数曲线

```mermaid
xychart-beta
    title "capture0x/redwitness 星数(近 5 点)"
    x-axis ["2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05"]
    y-axis "stars" 0 --> 148
    line [7, 39, 74, 121, 136]
```

2026-11-30 7 → 2026-12-05 136（+129）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-30 · 置信度 high · 依据 README sha `896efbe22cc3` · [字段定义](../../DATASET.md)*
