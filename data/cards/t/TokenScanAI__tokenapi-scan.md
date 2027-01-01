# TokenScanAI/tokenapi-scan

⭐ 13 · Python · NOASSERTION · 推送 2026-12-08 · [GitHub](https://github.com/TokenScanAI/tokenapi-scan) · [官网](https://tokenscanai.com) · 组织维护 · 中文 README

**检测 AI API 中转服务真伪与合规性的开源工具**

针对 AI API 中转（代理）服务的真伪与质量检测工具：输入 base_url + api_key + model，向中转发送探测请求，在字段级、协议级与密码学级与官方基线比对，回答真实性、能力完整性与协议合规三类问题。支持 Anthropic/OpenAI/Gemini 三种协议，含长上下文探针。可通过在线服务或零依赖 CLI 查询公开数据；本仓库仅含 Layer 1 公共契约，检测内核闭源。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | NOASSERTION |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- Claude thinking_signature 密码学验证（占 Claude 协议分数 25%）
- 三层 needle-in-haystack 长上下文探测（32k→1M tokens）
- 支持 Anthropic / OpenAI / Gemini 三协议共 27 项检测
- 提供只读 JSON API、A2A AgentCard 与 llms.txt 供 agent 接入

## 适用场景

- 使用 API 中转前核验其是否真的提供所宣称的模型
- 检测中转是否剥离 PDF/工具调用/长上下文等能力
- 通过 CLI 查询中转的信任等级、价格与路由候选

## 场景标签

`模型评测` · 领域:评测与运维

## 证据(README 行号)

> L10: > **TL;DR**: Open-source authenticity & quality detector for AI API relays (proxies).
> L147: > by `docs/standards/BRAND_INDEPENDENCE_AND_OSS_POLICY.md` into three layers and **not included in this repo**. Th
> L151: ## For AI agents & LLM tools (public data endpoints)

## 星数曲线

```mermaid
xychart-beta
    title "TokenScanAI/tokenapi-scan 星数(近 3 点)"
    x-axis ["2026-12-03", "2026-12-04", "2027-01-01"]
    y-axis "stars" 11 --> 14
    line [12, 13, 13]
```

2026-12-03 12 → 2027-01-01 13（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-29 · 置信度 high · 依据 README sha `ea5db5aa8117` · [字段定义](../../DATASET.md)*
