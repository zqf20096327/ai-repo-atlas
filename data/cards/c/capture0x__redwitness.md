# capture0x/redwitness

⭐ 179 · Python · AGPL-3.0 · 推送 2026-12-15 · [GitHub](https://github.com/capture0x/redwitness) · [官网](https://github.com/capture0x/redwitness/releases/latest) · 个人维护

**给 LLM 应用做渗透测试的 AI 安全平台**

面向自有或获授权的 LLM 应用、RAG 管道与 AI Agent 的渗透测试平台：攻击提示注入、越狱、系统提示泄漏、数据外泄、MCP 工具投毒等 15 类问题。测试在签名授权范围内执行，每个发现附带逐字证据、经 k-of-n 重放验证，并映射到 OWASP LLM Top 10、MITRE ATLAS 与 NIST AI RMF；judge 模型判定违规须引用原文。内置 146 个探针，支持自定义载荷文件。Docker Compose 部署，可无 API key 跑演示。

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

- 146 个内置探针覆盖 15 类攻击，含 12 技巧越狱集与 MCP 服务器审计
- 签名 scope + Governor 强制授权边界，云端 metadata 请求被屏蔽
- judge 判定须逐字引用回复原文，重放验证后才标记 verified
- 输出 OWASP 矩阵与 PDF/Word 客户报告，自托管无遥测

## 适用场景

- 上线前对自有聊天机器人做授权红队测试
- 审计 RAG 文档与向量库的注入与泄漏风险
- 审计 MCP 服务器的工具描述投毒与秘密暴露
- 生成给客户的合规测试报告

## 场景标签

`网络安全` · 领域:学习与行业

## 证据(README 行号)

> L3:  AI penetration testing platform for LLM applications
> L5: Find prompt injection, jailbreaks, system prompt leaks, data exfiltration and tool abuse in chatbots, RAG pipelines 
> L6: Every test runs inside a signed authorization scope, and every finding is proven with verbatim evidence, confirmed b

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
*卡片 v1 · prompt 1.4 · 生成 2026-12-09 · 置信度 high · 依据 README sha `f1d89b2be16e` · [字段定义](../../DATASET.md)*
