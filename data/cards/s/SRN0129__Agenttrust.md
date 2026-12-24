# SRN0129/Agenttrust

⭐ 24 · TypeScript · NOASSERTION · 推送 2026-12-24 · [GitHub](https://github.com/SRN0129/Agenttrust) · 个人维护

**给自主 AI Agent 提供零信任安全防护与审计的网关**

面向运行自主 AI Agent 的团队的安全控制平面：拦截每一次工具调用，扫描提示注入与数据泄露，按 AST 动词粒度做操作范围校验（如 SELECT 与 DROP 区分），对高风险操作引入人工一键审批，并把决策写入基于 NIST FIPS 204（ML-DSA）后量子签名的 Merkle 审计账本。核心网关以 Node.js 实现，防护能力拆分为多个可独立安装的 npm 包，提供 Python/LangChain 包装接口与 SOC 仪表盘，目标用户为需要对 Agent 行为做合规管控的企业。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | NOASSERTION |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 拦截工具调用并做提示注入与泄露扫描
- AST 动词级操作范围校验（SELECT vs DROP）
- 高风险操作原子化人工审批（HITL）
- FIPS 204 ML-DSA 后量子签名的 Merkle 审计账本

## 适用场景

- 为 LangChain/CrewAI 等框架的 Agent 加一层工具调用防护
- 满足 EU AI Act 等法规的日志与人工监督要求
- 防止 Agent 执行删库、泄露密钥等越权操作
- 对 Agent 决策链路做不可篡改的审计留痕

## 场景标签

`网络安全` · 领域:学习与行业

## 证据(README 行号)

> L23: **AgentTrust is the open zero-trust security control plane, cognitive black box, and post-quantum policy gateway th
> L29: > **The Solution**: AgentTrust intercepts every tool invocation, screens payloads for prompt injections and data le
> L83: |**`@srn0129/agenttrust` (Core Gateway)**|`v2.1.0`|Unified zero-trust control plane, cognitive CoT black box, and p

## 星数曲线

```mermaid
xychart-beta
    title "SRN0129/Agenttrust 星数(近 4 点)"
    x-axis ["2026-11-25", "2026-12-09", "2026-12-12", "2026-12-24"]
    y-axis "stars" 21 --> 25
    line [22, 23, 24, 24]
```

2026-11-25 22 → 2026-12-24 24（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-20 · 置信度 high · 依据 README sha `049a75b4e1cf` · [字段定义](../../DATASET.md)*
