# psiquis/open-autonomous-waf

⭐ 17 · Python · Apache-2.0 · 推送 2026-12-31 · [GitHub](https://github.com/psiquis/open-autonomous-waf) · [官网](https://ciberseguridad.blog/autonomous-waf-cloudflare-cualquier-waf/) · 个人维护

**从自有 Web 日志为 10 种 WAF 生成规则提案，人工审批**

OAW 读取用户已有的 Web 日志（经 SIEM 或 WAF API），检测 JA4 指纹、网络、User-Agent 等的异常增长，构建目标 WAF 可表达的规则并在最近 7 天历史流量上重放筛选，输出带理由与证据的规则提案；LLM 仅接收数字与标签做第二意见复核，不能写或批准规则。提供英西双语多租户 SOC 控制台、双审批、TOTP 可选二次验证、签名 webhook 与 HTTP API。目前仅 Cloudflare 经真实产品验证，其余基于厂商文档构建。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 支持 10 种 WAF 的规则生成，Cloudflare 经真实产品验证
- 日志源支持 Splunk、OpenSearch、Cortex XSIAM 及 Cloudflare/AWS/Azure/F5 API
- 规则重放历史流量筛选：最多触及 0.1% 过去流量
- 签名 webhook 对接 SOAR/n8n，带版本化契约与 HTTP API

## 适用场景

- 为已有 Cloudflare/AWS WAF 的团队从真实流量生成规则提案
- 多租户 SOC 中以双审批流程管理客户告警
- 通过 webhook 把告警接入 SOAR 或 n8n 自动化流程

## 场景标签

`网络安全` · 领域:学习与行业

## 证据(README 行号)

> L17: - **Your model, or none.** Local with Ollama, or Anthropic, OpenAI, xAI, DeepSeek, OpenRouter and compatible APIs. 
> L23: > It is not a WAF: it sits next to yours and proposes. Independent project, not affiliated with Cloudflare, whose A

## 星数曲线

```mermaid
xychart-beta
    title "psiquis/open-autonomous-waf 星数(近 2 点)"
    x-axis ["2027-01-01", "2027-01-02"]
    y-axis "stars" 16 --> 18
    line [17, 17]
```

2027-01-01 17 → 2027-01-02 17（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-31 · 置信度 high · 依据 README sha `c597dbc35268` · [字段定义](../../DATASET.md)*
