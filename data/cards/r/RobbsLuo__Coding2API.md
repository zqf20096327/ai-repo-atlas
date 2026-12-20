# RobbsLuo/Coding2API

⭐ 72 · Python · MIT · 推送 2026-12-19 · [GitHub](https://github.com/RobbsLuo/Coding2API) · [官网](https://github.com/RobbsLuo/Coding2API/pkgs/container/coding2api) · 个人维护 · 中文 README

**把14个编码渠道封装为 OpenAI/Anthropic 兼容 API 的网关**

面向自部署用户的 API 网关：将 CodeBuddy/WorkBuddy Code、TRAE、Qoder、GitHub Copilot、Qwen Code 等 14 个内置渠道及可选通用 OpenAI 兼容上游，统一封装为 OpenAI/Responses/Anthropic/Gemini 兼容端点。机制包括公共凭证池与健康度调度、多轮会话粘性、模型归一合并与别名、额度探测与自动签到、按人用量统计与 Key 配额限流、三角色管理与审计。README 声明其为逆向接口，仅供学习研究，未做安全审计。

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

- 14 个内置渠道统一封装为 OpenAI/Anthropic/Gemini 兼容多协议出口
- 公共凭证池：健康度选号、会话粘性、额度探测与自动签到
- 模型归一键合并、自定义别名与按请求特征分档选模型
- 按人/渠道/模型脱敏用量统计、月度账单导出与三角色审计

## 适用场景

- 把已有的编码助手凭证统一成 OpenAI 兼容 API 供工具调用
- 团队内按人统计用量并给 Key 设配额限流
- 多渠道凭证池的统一调度与故障切换

## 场景标签

`模型网关` `编码 Agent` · 领域:Agent 开发

## 证据(README 行号)

> L5: 把 14 个内置渠道（见 `KNOWN_PROVIDERS`，generic 不计入；CodeBuddy / WorkBuddy Code 国内 / 国际、TRAE SOLO、OpenCode Zen、OpenCode Go、Kil
> L14: - **多协议出口**：`/v1/chat/completions`（流式 / 非流式）、`/v1/completions`、`/v1/responses`（Codex CLI）、`/v1/messages`（Claude Cod
> L15: - **统一调度**：扁平名按健康度选号，`模型@渠道` 强制；免费渠道 → 在途最少 → 到期额度 → 健康度 / 冷却 → 剩余积分 → 同分按 id，多轮对话粘同一凭证；权重（`-1000..1000`）只在同一健康档内重排

## 星数曲线

```mermaid
xychart-beta
    title "RobbsLuo/Coding2API 星数(近 22 点)"
    x-axis ["2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-30", "2026-12-03", "2026-12-04", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-18", "2026-12-19", "2026-12-20"]
    y-axis "stars" 44 --> 74
    line [46, 47, 48, 49, 50, 51, 50, 51, 54, 55, 56, 57, 60, 62, 63, 65, 66, 67, 69, 70, 71, 72]
```

2026-11-21 46 → 2026-12-20 72（+26）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-20 · 置信度 mid · 依据 README sha `5e36c6ab01c4` · [字段定义](../../DATASET.md)*
