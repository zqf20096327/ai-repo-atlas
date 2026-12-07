# capture0x/redwitness

⭐ 148 · Python · AGPL-3.0 · 推送 2026-12-06 · [GitHub](https://github.com/capture0x/redwitness) · 个人维护

**LLM 应用的渗透测试平台：检测注入、越狱与数据泄漏**

面向聊天机器人、RAG 管道与 AI Agent 的安全测试平台：对授权目标发送测试消息，检测提示注入、越狱、系统提示泄漏、数据外泄、工具滥用与 MCP 工具投毒等 15 类攻击面。每次扫描需先签署授权范围（scope），由 Governor 逐请求强制限额；判定由 judge LLM 逐条核验并要求逐字引用，发现项经 k-of-n 重放确认后才标记 verified。内置 146 个探针，结果映射到 OWASP LLM Top 10、MITRE ATLAS 等框架，输出 PDF/Word 报告。Docker Compose 或 .deb 安装，自托管、无遥测。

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

- 签署授权范围 + Governor 逐请求限额，防止越权测试
- judge 模型逐字引用核验 + k-of-n 重放确认发现项
- 146 个内置探针，覆盖 OWASP LLM Top 10 与 MCP 服务器审计
- 输出 OWASP 矩阵与客户可交付的 PDF/Word 报告

## 适用场景

- 上线前对自有聊天机器人/RAG 应用做授权红队测试
- 审计 MCP 服务器的工具描述投毒与敏感信息暴露
- 生成可交付客户的 OWASP LLM Top 10 合规矩阵与报告

## 场景标签

`网络安全` · 领域:学习与行业

## 证据(README 行号)

> L3:  AI penetration testing platform for LLM applications
> L5: Find prompt injection, jailbreaks, system prompt leaks, data exfiltration and tool abuse in chatbots, RAG pipelines 
> L42: 3. **A judge model checks every answer.** It decides whether a rule was broken, and its verdict only counts when it

## 星数曲线

```mermaid
xychart-beta
    title "capture0x/redwitness 星数(近 7 点)"
    x-axis ["2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07"]
    y-axis "stars" 0 --> 162
    line [7, 39, 74, 121, 136, 146, 148]
```

2026-11-30 7 → 2026-12-07 148（+141）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-05 · 置信度 high · 依据 README sha `15cc58547fff` · [字段定义](../../DATASET.md)*
