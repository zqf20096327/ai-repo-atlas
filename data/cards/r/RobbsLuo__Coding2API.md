# RobbsLuo/Coding2API

⭐ 71 · Python · MIT · 推送 2026-12-18 · [GitHub](https://github.com/RobbsLuo/Coding2API) · [官网](https://github.com/RobbsLuo/Coding2API/pkgs/container/coding2api) · 个人维护 · 中文 README

**给团队用的多渠道编码凭证池网关，统一封装为 OpenAI 兼容 API**

将 14 个内置渠道（CodeBuddy/WorkBuddy Code 国内/国际、TRAE、Qoder、GitHub Copilot、Qwen Code 等）与可选通用 OpenAI 兼容上游封装为统一 API，支持 OpenAI/Responses/Anthropic/Gemini 等多协议出口。核心机制包括公共凭证池、按健康度调度与多轮会话粘性、模型名归一合并、额度探测与自动签到、按人用量统计与 Key 配额限流。基于 FastAPI 与 SQLite，支持 uv 源码运行和 Docker 部署，提供 Web 管理台与三角色权限。README 声明为逆向接口，仅供学习研究，未做安全审计。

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

- 14 个内置渠道统一封装为 OpenAI/Anthropic/Gemini 多协议兼容 API
- 公共凭证池与健康度调度、多轮对话会话粘性
- 按人/渠道/模型用量统计、月度账单与 CSV/JSONL 导出
- admin/operator/viewer 三角色与审计日志、Prometheus /metrics

## 适用场景

- 把多个编码渠道凭证汇成一个 API 地址给团队共用
- 按成员统计 LLM 用量并设置 Key 级配额
- 用任意 OpenAI 兼容客户端接入已有编码渠道凭证

## 场景标签

`模型网关` · 领域:Agent 开发

## 证据(README 行号)

> L5: 把 14 个内置渠道（见 `KNOWN_PROVIDERS`，generic 不计入；CodeBuddy / WorkBuddy Code 国内 / 国际、TRAE SOLO、OpenCode Zen、OpenCode Go、Kil
> L14: - **多协议出口**：`/v1/chat/completions`（流式 / 非流式）、`/v1/completions`、`/v1/responses`（Codex CLI）、`/v1/messages`（Claude Cod

## 星数曲线

```mermaid
xychart-beta
    title "RobbsLuo/Coding2API 星数(近 21 点)"
    x-axis ["2026-11-20", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-30", "2026-12-03", "2026-12-04", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-18", "2026-12-19"]
    y-axis "stars" 44 --> 73
    line [46, 47, 48, 49, 50, 51, 50, 51, 54, 55, 56, 57, 60, 62, 63, 65, 66, 67, 69, 70, 71]
```

2026-11-20 46 → 2026-12-19 71（+25）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 mid · 依据 README sha `9abe99eb47f1` · [字段定义](../../DATASET.md)*
