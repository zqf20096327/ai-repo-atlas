# RobbsLuo/Coding2API

⭐ 69 · Python · MIT · 推送 2026-12-16 · [GitHub](https://github.com/RobbsLuo/Coding2API) · [官网](https://github.com/RobbsLuo/Coding2API/pkgs/container/coding2api) · 个人维护 · 中文 README

**给开发者的多渠道编码订阅凭证池，封装为 OpenAI 兼容 API**

将 CodeBuddy（国内/国际）、TRAE SOLO、OpenCode Zen、Kilo、Qoder、CodeArts、OfficeAce、小浣熊、灵犀等上游渠道统一封装为 OpenAI / Responses / Anthropic / Gemini 兼容 API。核心机制包括公共凭证池与健康度调度、多轮会话粘性、模型列表按凭证加载、额度探测与签到、按人用量统计与月度账单导出、三角色权限与审计日志。明确声明为逆向接口、仅供学习研究，未做安全审计；需 Python 3.12+ / uv / Node.js 24+ 运行，官方文档只写 Linux/macOS 部署（Windows 走 WSL2/Docker）。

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

- 多协议出口：OpenAI chat/completions、Responses、Anthropic /v1/messages、Gemini SDK 形状、embeddings
- 凭证池健康度调度与权重重排、多轮对话粘同一凭证
- 三角色（admin/operator/viewer）、一次性激活、登录与写操作审计
- 脱敏统计、SSE 实时日志、Prometheus /metrics

## 适用场景

- 把多个编码订阅渠道的额度聚合成一个统一 API 供客户端调用
- 团队共享凭证池并按人统计用量与成本
- 需要流式、思考 token、模型别名等细节控制的自建客户端接入

## 场景标签

`模型网关` · 领域:Agent 开发

## 证据(README 行号)

> L8: 把 13 个内置渠道（CodeBuddy 国内 / 国际、TRAE SOLO、OpenCode Zen、OpenCode Go、Kilo、Qoder、CodeArts、OfficeAce、小浣熊、灵犀、GitHub Copilot、
> L15: - **多协议出口**：`/v1/chat/completions`（流式 / 非流式）、`/v1/completions`、`/v1/responses`（Codex CLI）、`/v1/messages`（Claude Cod

## 星数曲线

```mermaid
xychart-beta
    title "RobbsLuo/Coding2API 星数(近 22 点)"
    x-axis ["2026-11-18", "2026-11-19", "2026-11-20", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-30", "2026-12-03", "2026-12-04", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17"]
    y-axis "stars" 42 --> 71
    line [44, 45, 46, 47, 48, 49, 50, 51, 50, 51, 54, 55, 56, 57, 60, 62, 63, 65, 66, 67, 69, 69]
```

2026-11-18 44 → 2026-12-17 69（+25）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-09 · 置信度 mid · 依据 README sha `8b1abcb88529` · [字段定义](../../DATASET.md)*
