# GetSHIM/shim

⭐ 10 · Python · Apache-2.0 · 推送 2026-12-07 · [GitHub](https://github.com/GetSHIM/shim) · [官网](https://getshim.tech) · 组织维护

**面向 OpenAI/Anthropic/Gemini 流量的信任边界网关**

部署在应用与模型提供方之间的 HTTP 边界网关，每个请求经过四类处理：PII 检测与占位符替换（响应返回时还原，支持 mask/monitor/block/off 动作，基于列表与校验和而非模型）、按 RPM/TPM 与模型白名单的准入控制、基于内置价格目录的逐请求用量与成本记账（按 X-Shim-Tag 归属）、以及提供方错误体的脱敏。限制：不改写 payload 格式，提供方新增字段无需等待适配；社区版 Apache-2.0，多租户、持久记账、审计存证、角色与预算位于 ee/ 目录（Elastic License 2.0，非开源）。当前为 alpha，接口可能变动。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- PII 检测替换为占位符并在响应中还原，含土耳其身份证/税号/车牌等本土格式
- 准入控制：RPM/TPM 限流、模型白名单、重试循环检测，提供 Retry-After
- 基于内置价格目录的逐请求成本记账与 prompt-cache 差别计价
- 出站守卫（SHIM_EGRESS_GUARD）监控进程的 DNS 与连接行为

## 适用场景

- 应用调用 LLM API 前拦截并脱敏请求中的个人数据
- 按密钥或标签统计各团队的模型用量与成本
- 以仅改 base URL 的方式接入现有 OpenAI/Anthropic/Gemini 客户端

## 场景标签

`模型网关` `LLM 可观测性` · 领域:Agent 开发

## 证据(README 行号)

> L7:  One trust boundary for your AI traffic, without rewriting the payload.
> L33: One HTTP boundary between your application and the model provider. On every
> L189: Provider credentials come from `OPENAI_API_KEY`, `ANTHROPIC_API_KEY` or

## 星数曲线

```mermaid
xychart-beta
    title "GetSHIM/shim 星数(近 2 点)"
    x-axis ["2026-12-07", "2026-12-08"]
    y-axis "stars" 9 --> 11
    line [10, 10]
```

2026-12-07 10 → 2026-12-08 10（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-07 · 置信度 high · 依据 README sha `118a6efc4051` · [字段定义](../../DATASET.md)*
