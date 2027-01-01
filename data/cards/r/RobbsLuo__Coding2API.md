# RobbsLuo/Coding2API

⭐ 73 · Python · MIT · 推送 2026-12-31 · [GitHub](https://github.com/RobbsLuo/Coding2API) · [官网](https://github.com/RobbsLuo/Coding2API/pkgs/container/coding2api) · 个人维护 · 中文 README

**把多个编码渠道凭证封装成 OpenAI/Anthropic 兼容 API 的网关**

自托管 API 网关：将 15 个内置渠道（CodeBuddy/WorkBuddy Code、TRAE、Qoder、GitHub Copilot、Qwen Code、小浣熊、灵犀等）与可选通用 OpenAI 兼容上游统一封装为多协议出口（/v1/chat/completions、/v1/messages、/v1/responses、Gemini 端点、/v1/embeddings）。核心机制包括公共凭证池与健康度调度、多轮对话会话粘性、模型名归一与别名、按人用量统计与 Key 配额限流、三角色管理台。声明为逆向接口，仅供学习研究，未做安全审计。需 Python 3.12+/uv/Node.js，支持 Docker 部署。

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

- 15 个内置渠道统一封装为 OpenAI/Responses/Anthropic/Gemini 兼容多协议出口
- 公共凭证池、健康度调度与会话粘性，多轮对话固定同一凭证
- 模型名归一键合并与自定义别名、按请求特征分档选模型
- 按人/渠道/模型用量统计、Key 配额限流与脱敏审计日志

## 适用场景

- 团队共享多个编码渠道账号凭证并按人统计用量
- 让 Claude Code、Codex CLI 等客户端通过统一 API 接入这些渠道
- 为内部服务提供带配额限流的统一 LLM 网关

## 场景标签

`模型网关` · 领域:Agent 开发

## 证据(README 行号)

> L5: 把 15 个内置渠道（见 `KNOWN_PROVIDERS`，generic 不计入；CodeBuddy / WorkBuddy Code 国内 / 国际、TRAE SOLO、OpenCode Zen、OpenCode Go、Kil
> L14: - **多协议出口**：`/v1/chat/completions`（流式 / 非流式）、`/v1/completions`、`/v1/responses`（Codex CLI）、`/v1/messages`（Claude Cod
> L15: - **统一调度**：扁平名按健康度选号，`模型@渠道` 强制；免费渠道 → 在途最少 → 到期额度 → 健康度 / 冷却 → 剩余积分 → 同分按 id，多轮对话粘同一凭证；权重（`-1000..1000`）只在同一健康档内重排

## 星数曲线

```mermaid
xychart-beta
    title "RobbsLuo/Coding2API 星数(近 18 点)"
    x-axis ["2026-12-03", "2026-12-04", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-25", "2027-01-01"]
    y-axis "stars" 53 --> 74
    line [54, 55, 56, 57, 60, 62, 63, 65, 66, 67, 69, 70, 71, 72, 73, 72, 73, 73]
```

2026-12-03 54 → 2027-01-01 73（+19）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-01 · 置信度 mid · 依据 README sha `12c1ab6bfa69` · [字段定义](../../DATASET.md)*
