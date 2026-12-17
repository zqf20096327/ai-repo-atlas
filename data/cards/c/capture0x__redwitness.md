# capture0x/redwitness

⭐ 182 · Python · AGPL-3.0 · 推送 2026-12-16 · [GitHub](https://github.com/capture0x/redwitness) · [官网](https://github.com/capture0x/redwitness/releases/latest) · 个人维护

**AI 渗透测试平台：检测 LLM 应用的注入与数据泄露**

面向 LLM 应用的安全测试平台，覆盖聊天机器人、RAG 管道与 AI Agent，检测提示注入、越狱、系统提示泄露、数据外泄、工具滥用、记忆投毒、向量库暴露与 MCP 服务器风险等。机制上以签名授权范围约束每一次请求，Judge 模型须引用原文才计判定，发现项经 k-of-n 重放确认后标记为 verified，结果映射到 OWASP LLM Top 10、MITRE ATLAS 与 NIST AI RMF。146 个内置探针，支持自带载荷，Docker Compose 一键部署，无遥测，AGPL-3.0 许可，仅限授权测试。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `viral` | AGPL-3.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 签名 scope 与 Governor 限制每条请求，未经授权不发送
- Judge 模型判定须引用目标回复原文，k-of-n 重放确认后报告
- 146 个内置探针，覆盖 OWASP LLM Top 10 与 11 个高级场景
- MCP/A2A agent 卡片只读审计，支持 PDF/Word 报告与哈希链审计

## 适用场景

- 上线前对自有聊天机器人做注入与越狱测试
- 审计 RAG 应用与 Agent 的工具滥用和数据泄露风险
- 输出可交给客户的合规测试报告与 OWASP 矩阵

## 场景标签

`网络安全` · 领域:学习与行业

## 证据(README 行号)

> L5: Find prompt injection, jailbreaks, system prompt leaks, data exfiltration and tool abuse in chatbots, RAG pipelines 
> L6: Every test runs inside a signed authorization scope, and every finding is proven with verbatim evidence, confirmed b
> L43: 2. **RedWitness attacks.** It sends test messages from its library (or yours) to the target, inside those limits. A

## 星数曲线

```mermaid
xychart-beta
    title "capture0x/redwitness 星数(近 14 点)"
    x-axis ["2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-16", "2026-12-17"]
    y-axis "stars" 0 --> 196
    line [7, 39, 74, 121, 136, 146, 148, 151, 159, 165, 168, 178, 179, 179]
```

2026-11-30 7 → 2026-12-17 179（+172）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 high · 依据 README sha `fb1dd4807c2c` · [字段定义](../../DATASET.md)*
