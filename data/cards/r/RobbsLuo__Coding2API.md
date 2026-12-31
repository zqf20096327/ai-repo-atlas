# RobbsLuo/Coding2API

⭐ 73 · Python · MIT · 推送 2026-12-30 · [GitHub](https://github.com/RobbsLuo/Coding2API) · [官网](https://github.com/RobbsLuo/Coding2API/pkgs/container/coding2api) · 个人维护 · 中文 README

**把多个编程助手渠道封装成 OpenAI/Anthropic 兼容 API 的网关**

自托管 API 网关：将 CodeBuddy/WorkBuddy Code、TRAE、Qoder、GitHub Copilot 等 15 个内置渠道与可选通用 OpenAI 兼容上游统一封装为 OpenAI/Responses/Anthropic/Gemini 兼容端点。机制包括公共凭证池与按健康度调度、多轮会话粘同一凭证、模型归一与别名、额度探测与自动签到、按人/渠道/模型用量统计与月度账单、三角色权限与审计日志。要求 Linux/macOS、Python 3.12+、uv、Node.js 24+；声明为逆向接口，仅供学习研究，未做安全审计。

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

- 多协议出口：/v1/chat/completions、/v1/messages（Claude Code）、/v1/responses（Codex CLI）、Gemini 端点与 /v1/embeddings
- 公共凭证池、统一模型名、健康度调度与会话粘性
- 按人/渠道/模型用量统计、OpenRouter 刊例价成本估算、CSV/JSONL 导出
- 管理台支持中英文界面切换、审计日志与服务端日志脱敏

## 适用场景

- 让任意 OpenAI 兼容客户端接入已有的编程助手渠道凭证
- 团队内按人统计用量并做 Key 配额限流
- 统一管理多个渠道凭证并自动调度选号

## 场景标签

`模型网关` `编码 Agent` · 领域:Agent 开发

## 证据(README 行号)

> L5: 把 15 个内置渠道（见 `KNOWN_PROVIDERS`，generic 不计入；CodeBuddy / WorkBuddy Code 国内 / 国际、TRAE SOLO、OpenCode Zen、OpenCode Go、Kil
> L14: - **多协议出口**：`/v1/chat/completions`（流式 / 非流式）、`/v1/completions`、`/v1/responses`（Codex CLI）、`/v1/messages`（Claude Cod

## 星数曲线

```mermaid
xychart-beta
    title "RobbsLuo/Coding2API 星数(近 19 点)"
    x-axis ["2026-12-02", "2026-12-03", "2026-12-04", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-25", "2026-12-31"]
    y-axis "stars" 49 --> 75
    line [51, 54, 55, 56, 57, 60, 62, 63, 65, 66, 67, 69, 70, 71, 72, 73, 72, 73, 73]
```

2026-12-02 51 → 2026-12-31 73（+22）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-30 · 置信度 mid · 依据 README sha `9d72327df771` · [字段定义](../../DATASET.md)*
