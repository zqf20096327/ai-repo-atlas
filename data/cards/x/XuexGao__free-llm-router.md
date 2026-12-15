# XuexGao/free-llm-router

⭐ 82 · TypeScript · MIT · 推送 2026-12-13 · [GitHub](https://github.com/XuexGao/free-llm-router) · 个人维护 · 中文 README

**把 15 家供应商账号池聚合成一个 OpenAI/Anthropic 兼容 API 的网关**

运行在 Cloudflare Workers 上的 LLM API 网关：通过账号池管理 15 家供应商（腾讯 Buddy/WorkBuddy、Cline、MiniMax、TRAE、Qoder、智谱 ZCode 等），提供 OpenAI Chat Completions、Responses 与 Anthropic Messages 三种兼容端点，模型名用 provider/ 前缀路由；附签到与成长任务自动化、凭据自动续期与 AES-GCM 加密、子密钥签发（用量/IP/模型限制）、用量统计与管理面板。仅限本人授权账号自用，Free 计划 CPU 10 ms/请求为硬上限。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 三种兼容端点：OpenAI Chat / Responses / Anthropic Messages（含 count_tokens）
- 15 家供应商账号池，12 家支持凭据自动续期
- aggregate 虚拟供应商按「积分最快作废」规则选渠道，失败自动换号
- 子密钥可逐把限制请求数、Token、来源 IP（CIDR）与可用模型

## 适用场景

- 给 Codex CLI / Claude Code 等客户端提供一个统一 API 入口
- 在面板内统一管理多家供应商的账号登录、签到与凭据续期
- 为外部使用者签发带用量与 IP 限制的受限 API 密钥

## 场景标签

`模型网关` · 领域:Agent 开发

## 证据(README 行号)

> L3: 把多个大模型供应商的账号池，聚合成**一个 OpenAI 兼容的 API**，外加任务自动化
> L19: - **15 家供应商** —— 统一 `Provider` 接口，模型名用 `provider/model` 前缀路由。
> L13: - **OpenAI 兼容网关** —— `GET /v1/models`、`POST /v1/chat/completions`，流式与非流式，

## 星数曲线

```mermaid
xychart-beta
    title "XuexGao/free-llm-router 星数(近 3 点)"
    x-axis ["2026-12-10", "2026-12-12", "2026-12-15"]
    y-axis "stars" 80 --> 83
    line [81, 82, 82]
```

2026-12-10 81 → 2026-12-15 82（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-10 · 置信度 high · 依据 README sha `0a9903a9ad9a` · [字段定义](../../DATASET.md)*
