# LastSearch-HQ/lastsearch

⭐ 20 · TypeScript · Apache-2.0 · 推送 2026-12-20 · [GitHub](https://github.com/LastSearch-HQ/lastsearch) · [官网](https://lastsearch.ai) · 个人维护

**为 AI agent 提供证据核验与引用搜索的验证服务**

LastSearch 是面向 agent 开发者的验证与研究基础设施服务：对 agent 即将执行的声明（付款、回复客户、申报等）对照自有文档与网络逐条核验，输出 verified/contradicted/partial/unverifiable 判定与引用原文，并给出 allow/correct/escalate/block 决策。机制包括规则先行比对（金额、日期、账号等不调模型）、无引文不出判定、可收紧不可放宽的策略、每响应审计记录与 Ed25519 签名证据记录。无高级密钥时回退为仅关键词验证。通过 REST API、Python SDK、MCP 工具三种等价接口提供。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- verify-before-act：每条判定附来源引文，整体决策 allow/correct/escalate/block
- 规则先于模型：金额、日期、账号等精确比对，不调模型与搜索
- 16 步验证管线：原子声明拆分、混合检索、域名权威评分、矛盾检测、URL 存活探测、内容完整性扫描
- 签名证据记录：SHA-256 内容哈希与 Ed25519 签名的可回放审计链

## 适用场景

- agent 执行付款或对外回复前拦截被来源反驳的声明
- fact-checking 研究任务需要带置信分数的引用式搜索
- 为 agent 引用的 URL 标注存活状态以防止虚构引用

## 场景标签

`科研工具` · 领域:学习与行业

## 证据(README 行号)

> L9: **Verify every claim before your agent acts.** LastSearch checks what an agent is about to act on (a payment, a repl
> L39: The same call is available as `POST /verify`, as `client.verify(...)` in the Python SDK and as the `verify` MCP too
> L15: It is also research infrastructure: real-time web search, evidence extraction and cited answers with an estimated c

## 星数曲线

```mermaid
xychart-beta
    title "LastSearch-HQ/lastsearch 星数(近 2 点)"
    x-axis ["2026-11-22", "2026-12-21"]
    y-axis "stars" 19 --> 21
    line [20, 20]
```

2026-11-22 20 → 2026-12-21 20（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-20 · 置信度 high · 依据 README sha `f72e21d4f2b9` · [字段定义](../../DATASET.md)*
