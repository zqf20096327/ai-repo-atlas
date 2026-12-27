# canarybyte/veridrop

⭐ 857 · Python · AGPL-3.0 · 推送 2026-12-17 · [GitHub](https://github.com/canarybyte/veridrop) · [官网](https://veridrop.app) · 个人维护 · 中文 README

**检测 AI API 中转站真伪的开源工具：验证转发的是否为宣称模型**

针对 AI API 中转（relay/proxy）服务的真伪与合规检测工具：输入 base_url、api_key 与模型名，运行一组探针请求，将响应与官方 API 基线做字段级、协议级、加密级对比，输出真伪、能力剥离、协议合规三方面结论。支持 Anthropic Messages、OpenAI Chat Completions、Gemini OpenAI 兼容三种协议，核心机制包括 Claude thinking_signature 加密签名校验、三层 needle-in-haystack 长上下文探针、usage 字段后端指纹识别。提供线上服务（veridrop.app）、CLI 与可自托管的 Web 服务，AGPL-3.0 许可，Python 3.10+。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `viral` | AGPL-3.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- Claude 协议 thinking_signature 加密签名校验，判断是否真实转发
- 三层 needle-in-haystack 长上下文探针，验证宣传的 context window
- usage 字段后端指纹（如 claude_cache_creation_* 残留）识别换芯中转站
- CLI 与 Web 服务均可自托管，检测逻辑与评分权重开源公开

## 适用场景

- 接入中转站前验证拿到的是否为宣称的 Claude/GPT/Gemini 模型
- 检查中转站是否剥离 PDF、Tool Use、Thinking、长上下文等能力
- 查看社区中转站红黑榜再选购中转服务

## 场景标签

`模型评测` · 领域:评测与运维

## 证据(README 行号)

> L5: **Veridrop is an open-source authenticity and compliance checker for AI API
> L68: 一个开源的 AI API 中转站(relay / proxy)真伪与质量检测工具。给定一个 `base_url + api_key + model`,自动跑一组探针请求,把结果跟「官方真品基线」做**字段级、协议级、加密级**对比
> L174: ### B. 自托管(CLI + Web 服务)

## 星数曲线

```mermaid
xychart-beta
    title "canarybyte/veridrop 星数(近 26 点)"
    x-axis ["2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27"]
    y-axis "stars" 780 --> 861
    line [786, 789, 791, 796, 797, 801, 806, 809, 813, 816, 819, 822, 823, 826, 827, 832, 835, 840, 841, 842, 846, 847, 849, 851, 852, 855]
```

2026-11-28 786 → 2026-12-27 855（+69）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 high · 依据 README sha `4e008186fde6` · [字段定义](../../DATASET.md)*
