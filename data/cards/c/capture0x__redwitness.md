# capture0x/redwitness

⭐ 203 · Python · AGPL-3.0 · 推送 2026-12-26 · [GitHub](https://github.com/capture0x/redwitness) · [官网](https://github.com/capture0x/redwitness/releases/latest) · 个人维护

**LLM 应用的 AI 渗透测试平台：测注入越狱与数据泄露**

针对聊天机器人、RAG 管道与 AI agent 的安全测试平台：内置 146 个探针覆盖提示注入、越狱、系统提示泄露、跨用户泄露、工具滥用、向量库暴露、模型供应链与 MCP/A2A 审计等类别。每次扫描在签名授权范围内执行，判定由独立 judge 模型完成并须逐字引用回复，发现经 k-of-n 重放确认后标记 verified。结果映射到 OWASP LLM Top 10、MITRE ATLAS、NIST AI RMF，输出 PDF/Word 报告。Docker Compose 一键自托管，无遥测。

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

- 签名授权范围（scope）与 Governor 对每个请求强制限额
- judge 判定须逐字引用回复，k-of-n 重放确认后才报 verified
- 146 个内置探针 + 自带 payload（TXT/JSON/JSONL/CSV/YAML）
- MCP/A2A server 审计与向量库暴露检测，结果映射多安全框架

## 适用场景

- 上线前对自有 LLM 应用做提示注入与越狱测试
- 审计 RAG 文档、工具与 agent 是否存在数据外泄路径
- 对 MCP server 做只读的投毒工具描述检测
- 生成客户可交付的合规测试报告（OWASP 矩阵）

## 场景标签

`网络安全` · 领域:学习与行业

## 证据(README 行号)

> L3:  AI penetration testing platform for LLM applications
> L44: 1. **You sign a scope.** It says which chatbot or API you may test, which kinds of attack, for how long and how man
> L87: **Ready to run:** 146 built-in probes: an OWASP LLM Top 10 starter kit, an extended kit with about ten probes per c

## 星数曲线

```mermaid
xychart-beta
    title "capture0x/redwitness 星数(近 25 点)"
    x-axis ["2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-16", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-29"]
    y-axis "stars" 0 --> 222
    line [7, 39, 74, 121, 136, 146, 148, 151, 159, 165, 168, 178, 179, 182, 184, 186, 188, 191, 194, 197, 198, 200, 201, 203, 203]
```

2026-11-30 7 → 2026-12-29 203（+196）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-24 · 置信度 high · 依据 README sha `caf0a2ff6c35` · [字段定义](../../DATASET.md)*
