# Aaron-gx/ChinaCPA

⭐ 18 · Go · 推送 2026-12-05 · [GitHub](https://github.com/Aaron-gx/ChinaCPA) · 个人维护 · 中文 README

**纳管六大国产 AI 平台账号的多协议反代网关**

以 Go 单二进制运行的国产大模型平台账号聚合网关：纳管 WorkBuddy/Trae/豆包/Qoder/千问办公/Qwen 六个平台，支持 OAuth/PKCE/扫码/Cookie/PAT 等接入方式，自动签到、额度刷新与计费统计。对外暴露 OpenAI Chat/Responses 与 Anthropic Messages 三协议端点，供 OpenAI SDK、Codex CLI、Claude Code 等客户端接入；支持模型发布、多渠道路由、故障转移与请求审计。README 声明仅供个人学习研究使用。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `none` | — |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 兼容 OpenAI Chat/Responses 与 Anthropic Messages 三协议的统一网关
- 六大平台每日自动签到与配额刷新（SSE 实时推送）
- 模型多渠道路由：优先级故障转移与加权轮询
- 基于 bbolt 的请求级审计与人民币折算计费估算

## 适用场景

- 把多个国产 AI 平台账号聚合成一个 OpenAI 兼容端点
- 让 Codex CLI / Claude Code / Cursor 接入国产模型额度
- 集中查看各平台积分额度与用量成本
- 多账号轮询与故障转移保障可用性

## 场景标签

`模型网关` · 领域:Agent 开发

## 证据(README 行号)

> L7: > 一站式纳管多家国产 AI 平台账号，自动签到攒积分、自动刷新额度、自动统计计费，一个统一网关同时兼容 **OpenAI Chat / OpenAI Responses (Codex) / Anthropic Messages (
> L23:  - 原生支持 `POST /v1/chat/completions`（OpenAI SDK）、`POST /v1/responses`（Codex CLI）与 `POST /v1/messages`（Claude Code）；

## 星数曲线

```mermaid
xychart-beta
    title "Aaron-gx/ChinaCPA 星数(近 12 点)"
    x-axis ["2026-12-02", "2026-12-05", "2026-12-06", "2026-12-10", "2026-12-12", "2026-12-17", "2026-12-19", "2026-12-21", "2026-12-22", "2026-12-24", "2026-12-31", "2027-01-01"]
    y-axis "stars" 7 --> 19
    line [8, 9, 10, 11, 12, 13, 14, 15, 16, 17, 18, 18]
```

2026-12-02 8 → 2027-01-01 18（+10）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 high · 依据 README sha `d04e80387b9c` · [字段定义](../../DATASET.md)*
