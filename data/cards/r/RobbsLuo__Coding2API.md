# RobbsLuo/Coding2API

⭐ 51 · Python · MIT · 推送 2026-11-29 · [GitHub](https://github.com/RobbsLuo/Coding2API) · [官网](https://github.com/RobbsLuo/Coding2API/pkgs/container/coding2api) · 个人维护 · 中文 README

**把十个编程渠道封装成 OpenAI/Anthropic 兼容 API 的网关**

将 CodeBuddy（国内/国际）、TRAE SOLO、OpenCode Zen、Kilo、Qoder、CodeArts、OfficeAce、小浣熊、灵犀等上游渠道的凭证封装为公共凭证池，对外提供 /v1/chat/completions、/v1/messages、/v1/responses 等多协议端点。核心机制包括按健康度与到期额度的调度、多轮会话粘性、模型名归一、额度探测与签到自动化、三角色权限与审计日志、按人用量与月度账单统计。README 声明其为逆向接口，仅供学习研究，未做安全审计。部署要求 Python 3.12+/uv/Node.js，支持 Docker。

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

- 多协议出口：OpenAI、Responses、Anthropic、Gemini SDK 兼容端点
- 公共凭证池：健康度调度、会话粘性、到期额度优先
- 额度探测、每日签到与成长中心自动化
- 三角色权限、审计日志、脱敏用量统计与月度账单

## 适用场景

- 团队把多渠道凭证汇成一个 API 供成员共享使用
- 用 OpenAI 兼容客户端统一调用多个上游编程渠道
- 按人统计 token 用量与成本并导出账单

## 场景标签

`模型网关` · 领域:Agent 开发

## 证据(README 行号)

> L8: 把十路渠道——**CodeBuddy**（国内 / 国际两个独立渠道）、**TRAE SOLO**、**OpenCode Zen**、**Kilo**、**Qoder**、**CodeArts**、**OfficeAce**、**小
> L15: - **多协议出口**：`/v1/chat/completions`（流式 / 非流式）、`/v1/responses`（Codex CLI）、`/v1/messages`（Claude Code）、`/v1beta/models

## 星数曲线

```mermaid
xychart-beta
    title "RobbsLuo/Coding2API 星数(近 21 点)"
    x-axis ["2026-10-29", "2026-10-30", "2026-10-31", "2026-11-01", "2026-11-06", "2026-11-08", "2026-11-10", "2026-11-11", "2026-11-13", "2026-11-15", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-30", "2026-12-01"]
    y-axis "stars" 21 --> 53
    line [28, 29, 32, 34, 23, 37, 39, 41, 42, 43, 44, 45, 46, 47, 48, 49, 50, 51, 50, 51, 51]
```

2026-10-29 28 → 2026-12-01 51（+23）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-01 · 置信度 mid · 依据 README sha `e5e60216b0de` · [字段定义](../../DATASET.md)*
