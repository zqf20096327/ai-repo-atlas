# dufeisolo/model-check-core

⭐ 21 · Python · Apache-2.0 · 推送 2026-12-29 · [GitHub](https://github.com/dufeisolo/model-check-core) · [官网](https://model-check.org) · 个人维护 · 中文 README

**验真 LLM API 中转是否真为所声明模型的指纹检测工具**

以黑盒行为指纹方式核验 OpenAI/Anthropic 兼容端点是否真正提供其声明的模型：通过多语言短问题探针采集响应，用加权拉普拉斯平滑的对数似然打分判定一致性，无向量模型、无数据库依赖、不保留 API key。提供 A/B 即时比对、私有指纹库构建管线（采集/筛选/冻结/验证/巡检）与零 key 离线演示，退出码可接入 CI/CD 金丝雀。不捆绑生产题库，以防中转方配置绕过规则；v2.0 起不再兼容 v1 的 L1 协议探针。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- A/B 即时比对：可信官方端点直接对拍候选中转（默认 3 轮）
- 私有指纹库构建管线：collect→select→freeze→validate→inspect
- 自动识别 OpenAI Chat/Responses、Anthropic Messages、Gemini OpenAI 兼容协议
- 零 key 离线演示与 CI/CD 退出码（0/1/2）集成

## 适用场景

- 购买 LLM API 中转服务后核验是否被偷换为廉价模型
- 企业内网 LLM 网关的一致性巡检
- CI/CD 流程中对端点做定时金丝雀校验

## 场景标签

`模型评测` · 领域:评测与运维

## 证据(README 行号)

> L15: **Model Check Core** is an open-source, lightweight **L2 black-box LLM behavioral fingerprinting engine and bank-bu
> L32: - **Multi-Protocol Transport**: Auto-detects **OpenAI Chat Completions**, **OpenAI Responses**, **Anthropic Message

## 星数曲线

```mermaid
xychart-beta
    title "dufeisolo/model-check-core 星数(近 3 点)"
    x-axis ["2026-12-30", "2026-12-31", "2027-01-02"]
    y-axis "stars" 19 --> 22
    line [20, 21, 21]
```

2026-12-30 20 → 2027-01-02 21（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-30 · 置信度 high · 依据 README sha `ff9885c0e0fa` · [字段定义](../../DATASET.md)*
