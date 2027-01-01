# gogoapi-dev/llm-relay-doctor

⭐ 5 · JavaScript · MIT · 推送 2026-12-26 · [GitHub](https://github.com/gogoapi-dev/llm-relay-doctor) · 个人维护 · 中文 README

**为使用第三方 API 中转的开发者审计中转站协议与计费真实性**

一个零依赖的 Node.js 命令行工具，通过五类确定性线上信号审计 OpenAI/Anthropic/Gemini API 中转服务：隐藏系统提示注入检测、缓存命中真实性、原生协议与思考签名/工具调用格式、真实流式输出与速度、可选长上下文召回。面向使用 Claude Code、Codex CLI 等编码代理并接入第三方中转的开发者，可检测缓冲假流、缓存剥离、超额计费等问题。要求 Node.js >= 18，无 npm 依赖，19 个内置测试可离线运行。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 五类 100% 确定性的线上级协议审计信号
- 缓存冷/热对比测量真实 cache_read token 与 100 轮账单倍率
- 检测缓冲假流式与伪装 Responses 协议的中转
- 零 npm 依赖，npx 或 git clone 直接运行

## 适用场景

- 接入第三方中转后核验是否被注入隐藏系统提示
- 核查中转是否剥离 prompt cache 导致超额计费
- 验证中转是否真正支持原生 SSE 流式与工具调用
- 发布可脱敏的 JSON 审计报告用于社区反馈

## 场景标签

 · 领域:LLM 基础设施/API 审计

## 证据(README 行号)

> L3: > Zero-dependency deterministic health & protocol auditor for third-party **OpenAI / Anthropic / Gemini** API relays
> L17: Instead, it audits **five 100% deterministic, wire-level engineering signals** that directly affect whether your co
> L30: Requires **Node.js >= 18** (uses built-in `fetch`, `node:crypto`, `node:perf_hooks`; zero npm dependencies).

## 星数曲线

```mermaid
xychart-beta
    title "gogoapi-dev/llm-relay-doctor 星数(近 2 点)"
    x-axis ["2026-12-30", "2027-01-01"]
    y-axis "stars" 4 --> 6
    line [5, 5]
```

2026-12-30 5 → 2027-01-01 5（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-30 · 置信度 high · 依据 README sha `5c9232edf84c` · [字段定义](../../DATASET.md)*
