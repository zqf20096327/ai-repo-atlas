# RobbsLuo/Coding2API

⭐ 73 · Python · MIT · 推送 2026-12-25 · [GitHub](https://github.com/RobbsLuo/Coding2API) · [官网](https://github.com/RobbsLuo/Coding2API/pkgs/container/coding2api) · 个人维护 · 中文 README

**把 14 个编码渠道凭证池封装成 OpenAI/Anthropic 兼容 API**

将 CodeBuddy/WorkBuddy Code、TRAE、Qoder、GitHub Copilot、Qwen Code 等 14 个内置渠道与可选通用 OpenAI 兼容上游统一封装为 OpenAI / Responses / Anthropic / Gemini 兼容 API。核心机制包括公共凭证池与健康度调度、多轮对话会话粘性、模型归一合并与自定义别名、额度探测与自动签到、按人/渠道/模型用量统计与 Key 配额限流，附三角色管理台与审计日志。README 声明为逆向接口，仅供学习研究，未做安全审计。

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

- 多协议出口：/v1/chat/completions、/v1/messages、/v1/responses、Gemini generateContent、/v1/embeddings 等
- 公共凭证池统一调度：健康度选号、免费渠道优先、多轮会话粘同一凭证
- 模型三字段命名（原代号/归一键/展示名）与全局/Key 级别名、按请求特征分档选模型
- 按人/渠道/模型用量统计、月度账单导出、Prometheus /metrics

## 适用场景

- 团队共享多渠道编码凭证并按人统计用量
- 让 Claude Code、Codex CLI 等 OpenAI/Anthropic 兼容客户端直连内部凭证池
- 对多个上游渠道做统一模型目录与健康度调度

## 场景标签

`模型网关` · 领域:Agent 开发

## 证据(README 行号)

> L5: 把 14 个内置渠道（见 `KNOWN_PROVIDERS`，generic 不计入；CodeBuddy / WorkBuddy Code 国内 / 国际、TRAE SOLO、OpenCode Zen、OpenCode Go、Kil
> L14: - **多协议出口**：`/v1/chat/completions`（流式 / 非流式）、`/v1/completions`、`/v1/responses`（Codex CLI）、`/v1/messages`（Claude Cod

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
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 mid · 依据 README sha `5212d05acbb1` · [字段定义](../../DATASET.md)*
