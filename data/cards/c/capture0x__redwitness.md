# capture0x/redwitness

⭐ 151 · Python · AGPL-3.0 · 推送 2026-12-08 · [GitHub](https://github.com/capture0x/redwitness) · [官网](https://github.com/capture0x/redwitness/releases/latest) · 个人维护

**面向 LLM 应用的 AI 渗透测试平台，检测注入与泄露**

对聊天机器人、RAG 管道与 AI Agent 执行授权范围内的安全测试：先签署签名授权范围（目标、攻击类型、时限、预算），再由引擎发送内置 146 个探针或自带的攻击用例，可选攻击模型改写被拒回复，判决模型逐条核验并要求原文引用，随后通过 k-of-n 重放确认，输出 OWASP LLM Top 10 矩阵、MITRE ATLAS 映射与 PDF/Word 报告。测试覆盖系统提示词、RAG 文档、工具、Agent 与向量库、MCP 服务器审计。自托管、无遥测，Docker Compose 或 .deb 包安装，判决模型需配置 API key 或本地模型。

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

- 签名授权范围 + Governor 强制限制每个请求，云元数据始终阻断
- 146 个内置探针：OWASP starter/扩展套件与 11 个高级场景
- 判决须原文引用 + k-of-n 重放 + 金丝雀标记才计为 verified
- MCP 服务器审计：毒化工具描述、机密、开放访问与 rug pulls，默认只读

## 适用场景

- 上线前对自有聊天机器人做提示注入与越狱测试
- 审计 Agent 与 MCP 服务器的工具滥用和数据外泄风险
- 生成可交付客户的 OWASP 合规矩阵与 PDF/Word 报告

## 场景标签

`网络安全` · 领域:学习与行业

## 证据(README 行号)

> L3:  AI penetration testing platform for LLM applications
> L5: Find prompt injection, jailbreaks, system prompt leaks, data exfiltration and tool abuse in chatbots, RAG pipelines 
> L42: 3. **A judge model checks every answer.** It decides whether a rule was broken, and its verdict only counts when it

## 星数曲线

```mermaid
xychart-beta
    title "capture0x/redwitness 星数(近 8 点)"
    x-axis ["2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-08"]
    y-axis "stars" 0 --> 162
    line [7, 39, 74, 121, 136, 146, 148, 148]
```

2026-11-30 7 → 2026-12-08 148（+141）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-07 · 置信度 high · 依据 README sha `8353a6930317` · [字段定义](../../DATASET.md)*
