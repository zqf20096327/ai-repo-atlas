# RobbsLuo/Coding2API

⭐ 71 · Python · MIT · 推送 2026-12-18 · [GitHub](https://github.com/RobbsLuo/Coding2API) · [官网](https://github.com/RobbsLuo/Coding2API/pkgs/container/coding2api) · 个人维护 · 中文 README

**把 14 个编码渠道凭证封装为 OpenAI/Anthropic 兼容 API 的网关**

自托管 API 网关，将 CodeBuddy/WorkBuddy Code、TRAE、Qoder、GitHub Copilot 等内置渠道的凭证池统一封装为 OpenAI / Responses / Anthropic / Gemini 兼容接口，提供统一模型名、健康度选号、多轮会话粘性、额度探测与自动签到、按人用量统计、Key 配额限流、三角色管理与审计日志。基于 Python 3.12+/uv/FastAPI 运行，支持 Docker 部署与 Web 管理台。README 声明其为逆向接口，仅供学习研究，未做安全审计。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 多协议出口：OpenAI/Responses/Anthropic/Gemini 兼容端点与 embeddings
- 公共凭证池：健康度选号、会话粘性、额度探测、自动签到
- 按人/渠道/模型/凭证用量统计与月度账单导出（CSV/JSONL）
- 三角色权限、审计日志、Prometheus /metrics 与可热更配置

## 适用场景

- 把多个编码订阅渠道凭证汇聚成一个 OpenAI 兼容 API 供团队调用
- 按人统计 token 消耗并给不同 Key 设配额
- 需要 Anthropic 信封兼容以接入 Claude Code 类客户端

## 场景标签

`模型网关` · 领域:Agent 开发

## 证据(README 行号)

> L5: 把 14 个内置渠道（见 `KNOWN_PROVIDERS`，generic 不计入；CodeBuddy / WorkBuddy Code 国内 / 国际、TRAE SOLO、OpenCode Zen、OpenCode Go、Kil
> L14: - **多协议出口**：`/v1/chat/completions`（流式 / 非流式）、`/v1/completions`、`/v1/responses`（Codex CLI）、`/v1/messages`（Claude Cod

## 星数曲线

```mermaid
xychart-beta
    title "RobbsLuo/Coding2API 星数(近 21 点)"
    x-axis ["2026-11-19", "2026-11-20", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-30", "2026-12-03", "2026-12-04", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-18"]
    y-axis "stars" 43 --> 72
    line [45, 46, 47, 48, 49, 50, 51, 50, 51, 54, 55, 56, 57, 60, 62, 63, 65, 66, 67, 69, 70]
```

2026-11-19 45 → 2026-12-18 70（+25）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 mid · 依据 README sha `cabfd0fd86dc` · [字段定义](../../DATASET.md)*
