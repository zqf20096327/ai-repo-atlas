# capture0x/redwitness

⭐ 208 · Python · AGPL-3.0 · 推送 2026-12-29 · [GitHub](https://github.com/capture0x/redwitness) · [官网](https://github.com/capture0x/redwitness/releases/latest) · 个人维护

**对 LLM 应用做渗透测试的平台：注入/越狱/泄露检测并出具报告**

面向聊天机器人、RAG 管道与 AI agent 的安全测试平台：向目标发送内置或自带的攻击载荷，检测提示注入、越狱、系统提示泄露、数据外泄、工具滥用、向量库暴露等 15 类问题。流程为签名授权范围、可选攻击者模型改写、判官模型逐条裁决、重放确认后标记 verified，结果映射到 OWASP LLM Top 10、MITRE ATLAS、NIST AI RMF，输出 PDF/Word 报告。内置 146 个探针，支持自定义载荷文件。Docker Compose 自托管，无遥测；仅限授权测试。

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

- 签名 scope + Governor 强制每次请求的测试范围与预算
- 判官模型裁决须逐字引用原回复，k-of-n 重放确认后才计为 verified
- 146 个内置探针覆盖 OWASP LLM Top 10 及 11 个高级场景
- 只读 MCP/A2A agent 卡片审计与金丝雀数据泄露检测

## 适用场景

- 上线前对自家聊天机器人做授权渗透测试
- 为 RAG 系统检测文档投毒与跨用户数据泄露
- 审计 MCP server 工具描述中的隐藏指令
- 生成可交付客户的 PDF/Word 安全测试报告

## 场景标签

`网络安全` · 领域:学习与行业

## 证据(README 行号)

> L3:  AI penetration testing platform for LLM applications
> L45: 2. **RedWitness attacks.** It sends test messages from its library (or yours) to the target, inside those limits. A
> L46: 3. **A judge model checks every answer.** It decides whether a rule was broken, and its verdict only counts when it

## 星数曲线

```mermaid
xychart-beta
    title "capture0x/redwitness 星数(近 25 点)"
    x-axis ["2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-16", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-30", "2026-12-31"]
    y-axis "stars" 23 --> 224
    line [39, 74, 121, 136, 146, 148, 151, 159, 165, 168, 178, 179, 182, 184, 186, 188, 191, 194, 197, 198, 200, 201, 203, 208, 208]
```

2026-12-02 39 → 2026-12-31 208（+169）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-30 · 置信度 high · 依据 README sha `767f2de8ff58` · [字段定义](../../DATASET.md)*
