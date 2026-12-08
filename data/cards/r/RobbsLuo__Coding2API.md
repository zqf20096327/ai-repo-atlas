# RobbsLuo/Coding2API

⭐ 57 · Python · MIT · 推送 2026-12-06 · [GitHub](https://github.com/RobbsLuo/Coding2API) · [官网](https://github.com/RobbsLuo/Coding2API/pkgs/container/coding2api) · 个人维护 · 中文 README

**把多个 AI 编码订阅渠道封装成 OpenAI/Anthropic 兼容 API 的网关**

自托管 API 网关：将 12 个内置上游渠道（CodeBuddy 国内/国际、TRAE SOLO、OpenCode Zen、Kilo、Qoder、CodeArts、OfficeAce、小浣熊、灵犀、GitHub Copilot、Qwen Code）与可选通用 OpenAI 兼容上游统一封装为 OpenAI / Responses / Anthropic / Gemini 兼容端点。核心机制包括公共凭证池与三角色管理、按健康度与额度的凭证调度、多轮会话粘性、按渠道凭证加载模型列表、额度探测与签到、按人用量统计与审计日志。README 声明为逆向接口，仅供学习研究，未做安全审计，公网部署建议反向代理加鉴权。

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

- 多协议出口：/v1/chat/completions、/v1/responses、/v1/messages、/v1beta/generateContent、/v1/embeddings
- 公共凭证池：健康度调度、会话粘性、凭证权重与模型级限流
- 管理台：三角色（admin/operator/viewer）、审计日志、脱敏统计、Prometheus /metrics
- 模型名三字段归一（原代号/归一键/展示名）与自定义别名、按请求特征分档选模型

## 适用场景

- 团队共享多个 AI 编码订阅账号的额度，统一 API 出口
- 用 OpenAI 兼容客户端（如 Claude Code / Codex CLI）接入这些渠道
- 按人统计用量与成本，做内部账单与审计

## 场景标签

`模型网关` · 领域:Agent 开发

## 证据(README 行号)

> L8: 把 12 个内置渠道（CodeBuddy 国内 / 国际、TRAE SOLO、OpenCode Zen、Kilo、Qoder、CodeArts、OfficeAce、小浣熊、灵犀、GitHub Copilot、Qwen Code）与可
> L15: - **多协议出口**：`/v1/chat/completions`（流式 / 非流式）、`/v1/completions`、`/v1/responses`（Codex CLI）、`/v1/messages`（Claude Cod
> L16: - **统一调度**：扁平名按健康度选号，`模型@渠道` 强制。顺序：免费渠道 → 在途最少 → 到期额度（36h 主窗口，打平比 7 天）→ 健康度 / 分级冷却 → 同分按 id。凭证**权重**（`-1000..1000`）

## 星数曲线

```mermaid
xychart-beta
    title "RobbsLuo/Coding2API 星数(近 20 点)"
    x-axis ["2026-11-08", "2026-11-10", "2026-11-11", "2026-11-13", "2026-11-15", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-30", "2026-12-03", "2026-12-04", "2026-12-06", "2026-12-07", "2026-12-08"]
    y-axis "stars" 35 --> 59
    line [37, 39, 41, 42, 43, 44, 45, 46, 47, 48, 49, 50, 51, 50, 51, 54, 55, 56, 57, 57]
```

2026-11-08 37 → 2026-12-08 57（+20）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-07 · 置信度 mid · 依据 README sha `694cf4ccace3` · [字段定义](../../DATASET.md)*
