# RobbsLuo/Coding2API

⭐ 73 · Python · MIT · 推送 2026-12-25 · [GitHub](https://github.com/RobbsLuo/Coding2API) · [官网](https://github.com/RobbsLuo/Coding2API/pkgs/container/coding2api) · 个人维护 · 中文 README

**把 14 个编码助手渠道封装为 OpenAI 兼容 API 的网关**

以 FastAPI 实现的凭证池型 API 网关：将 CodeBuddy/WorkBuddy Code、TRAE、Qoder、GitHub Copilot、Qwen Code 等 14 个内置渠道的凭证统一托管，对外暴露 OpenAI/Responses/Anthropic/Gemini 兼容端点。核心机制包括公共凭证池、健康度调度与多轮会话粘性、模型归一合并与别名、额度探测与自动签到、按人用量统计与 Key 配额限流。README 声明其为逆向接口，仅供学习研究，未做安全审计。部署需 Python 3.12+/uv/Node.js，支持源码与 Docker 两种方式。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 14 个内置渠道统一封装为 OpenAI/Anthropic/Gemini 多协议端点
- 公共凭证池与健康度调度、多轮对话会话粘性
- 模型归一键合并、自定义别名与按请求特征分档选模型
- 按人/渠道/模型用量统计、月度账单导出与三角色权限体系

## 适用场景

- 给团队已有的多个编码助手账号建统一 API 入口
- 用 OpenAI 兼容客户端接入各渠道模型并统计用量
- 多人共享凭证池并按人限流与计费统计

## 场景标签

`模型网关` `编码 Agent` · 领域:Agent 开发

## 证据(README 行号)

> L5: 把 14 个内置渠道（见 `KNOWN_PROVIDERS`，generic 不计入；CodeBuddy / WorkBuddy Code 国内 / 国际、TRAE SOLO、OpenCode Zen、OpenCode Go、Kil
> L14: - **多协议出口**：`/v1/chat/completions`（流式 / 非流式）、`/v1/completions`、`/v1/responses`（Codex CLI）、`/v1/messages`（Claude Cod
> L43: 前置：**Linux 或 macOS**（Windows 用 WSL2 / Docker，见「部署注意」）、Python 3.12+、uv、Node.js 24+、pnpm 10+（仅前端构建）。

## 星数曲线

```mermaid
xychart-beta
    title "RobbsLuo/Coding2API 星数(近 21 点)"
    x-axis ["2026-11-27", "2026-11-28", "2026-11-30", "2026-12-03", "2026-12-04", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-25", "2026-12-26"]
    y-axis "stars" 48 --> 75
    line [51, 50, 51, 54, 55, 56, 57, 60, 62, 63, 65, 66, 67, 69, 70, 71, 72, 73, 72, 73, 73]
```

2026-11-27 51 → 2026-12-26 73（+22）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-25 · 置信度 mid · 依据 README sha `b049fc2039e2` · [字段定义](../../DATASET.md)*
