# CassiopeiaCode/CosyRedactGateway

⭐ 110 · JavaScript · Apache-2.0 · 推送 2026-11-23 · [GitHub](https://github.com/CassiopeiaCode/CosyRedactGateway) · 个人维护 · 中文 README

**为程序员在 LLM 调用前脱敏凭据的网关**

Cosy 是一个面向程序员的 LLM 凭据脱敏网关：请求转发到 OpenAI/Anthropic 上游前，用高熵统计检测、结构化规则、Gitleaks 兼容规则识别凭据与个人信息，替换为可逆占位符，并在 JSON 响应、SSE 流和工具调用参数中原样还原。单文件核心（worker.js），无状态、请求级映射不持久化，可运行于 Cloudflare Workers、Deno、Node.js 20+，本地运行无需安装运行时依赖。上游认证头按设计转发，脱敏只覆盖受检查的 JSON 正文。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 高熵凭据检测：对无固定格式的随机文本块做长度感知的字符交叉熵评分
- 占位符在 JSON、SSE 流与工具调用参数中透明还原，映射仅存在于当前请求
- HPSIBEGM 字母开关组合 7 类检测器，含 218 条 Gitleaks 兼容规则
- 单文件核心可部署到 Cloudflare Workers、Deno 或 Node.js 20+

## 适用场景

- 让本机开发工具的 LLM 调用先经过网关，脱敏凭据后再发往上游
- 为现有支持自定义 Base URL 的客户端加一层凭据/PII 检测
- 在云端 Worker 中对转发到 OpenAI/Anthropic 的请求做正文脱敏

## 场景标签

`网络安全` · 领域:学习与行业

## 证据(README 行号)

> L23: **Cosy 是面向程序员的 LLM 凭据脱敏网关，核心是高熵凭据检测（High-entropy credential detection）。** 它不仅匹配已知密钥格式，还对符合条件的文本块进行统计评分，寻找随机形态的凭据候选，
> L27: **面向程序员的本地优先用法：把 Cosy 跑在本机，让受支持的 LLM 调用经过它。** 下方示例统一使用 `/$https://…`，启用全部检测器。

## 星数曲线

```mermaid
xychart-beta
    title "CassiopeiaCode/CosyRedactGateway 星数(近 6 点)"
    x-axis ["2026-11-07", "2026-11-08", "2026-11-22", "2026-11-29", "2026-12-06", "2026-12-07"]
    y-axis "stars" 104 --> 111
    line [105, 107, 108, 109, 110, 110]
```

2026-11-07 105 → 2026-12-07 110（+5）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-28 · 置信度 mid · 依据 README sha `71bc614f5cde` · [字段定义](../../DATASET.md)*
