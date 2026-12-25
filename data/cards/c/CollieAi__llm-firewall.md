# CollieAi/llm-firewall

⭐ 47 · MIT · 推送 2026-12-24 · [GitHub](https://github.com/CollieAi/llm-firewall) · [官网](https://collieai.io) · 组织维护

**给 LLM 应用加安全代理：拦截注入攻击、遮蔽 PII、记录每次调用**

CollieAi 的 LLM Firewall 是部署在应用与 LLM 服务商之间的透明安全代理，用户只需更换 base_url 与 API key 即可接入。核心机制包括：基于正则、校验和（Luhn/MOD-97）与 Aho-Corasick 字典的 PII 检测与遮蔽；10-50ms 的轻量 ML 分类器加可选 LLM 分析检测提示注入与越狱；6 类可配置规则支持 monitor/enforce 两种模式，输入输出独立过滤；全量审计日志与仪表盘。README 提供 Docker Compose 自托管部署文档，商业版增加本地化部署、SSO 与 SIEM 集成。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- OpenAI 兼容 drop-in 代理，更换 base_url 即接入，无需 SDK
- 三层提示注入检测：字典匹配 + ML 分类器（10-50ms）+ 可选 LLM 分析
- PII 检测：正则 + Luhn/MOD-97 校验和 + Aho-Corasick 字典
- 输入输出双向规则过滤，monitor/enforce 双模式，全量审计日志

## 适用场景

- 应用调用 GPT/Claude 前自动遮蔽用户输入中的信用卡、密钥等敏感信息
- 实时拦截提示注入与越狱攻击，保护 RAG 管道免受文档中的间接注入
- 企业需要集中管理多条业务线的 LLM 安全策略与审计日志
- 接入自托管模型（vLLM/Ollama）时同样施加安全过滤

## 场景标签

`网络安全` · 领域:学习与行业

## 证据(README 行号)

> L7: Drop-in, provider-agnostic AI guardrails proxy that masks PII, blocks prompt injection & jailbreaks, and logs every 
> L20: **LLM Firewall** by CollieAi is a **drop-in security proxy** that sits between your application and the LLM provide
> L26: - **Drop-in OpenAI-compatible proxy** — change `base_url` and the API key, keep your SDK. Python, Node.js, Go, curl

## 星数曲线

```mermaid
xychart-beta
    title "CollieAi/llm-firewall 星数(近 2 点)"
    x-axis ["2026-11-26", "2026-12-25"]
    y-axis "stars" 46 --> 48
    line [47, 47]
```

2026-11-26 47 → 2026-12-25 47（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-25 · 置信度 high · 依据 README sha `818b6fc9c5b0` · [字段定义](../../DATASET.md)*
