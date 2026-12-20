# TU-Wien-dataLAB/aqueduct

⭐ 35 · Python · BSD-3-Clause · 推送 2026-12-18 · [GitHub](https://github.com/TU-Wien-dataLAB/aqueduct) · [官网](https://tu-wien-datalab.github.io/aqueduct/) · 组织维护

**自托管 AI 网关：为组织提供 LLM 接入管理与控制**

基于 LiteLLM Router SDK 与 Django 构建的可自托管 AI 网关，定位为用户自助服务的 LLM 网关。提供令牌认证与 OIDC、按组织/团队/用户/令牌的模型与 MCP 服务器访问控制、多级速率限制、用量记录与分析，以及经 Apache Tika 的文件文本提取。对外暴露 OpenAI 兼容 API，覆盖流式/非流式补全、嵌入、批处理、语音合成与转录、图像生成，并支持 MCP 服务器管理与代理。项目处于初始开发阶段，尚无稳定公开版本。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | BSD-3-Clause |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- OpenAI 兼容 API：补全、嵌入、批处理、音频转录、图像生成
- 基于组织/团队/用户/令牌的模型与 MCP 服务器允许/拒绝规则
- 多级速率限制（每分钟请求数与输入/输出 token）
- MCP 服务器管理与基于会话的 MCP 协议支持

## 适用场景

- 为团队统一发放与管理 LLM API 密钥和访问权限
- 记录与统计组织内的模型调用用量
- 在网关侧限制各团队的请求与 token 速率
- 接入 MCP 服务器以扩展工具调用

## 场景标签

`模型网关` · 领域:Agent 开发

## 证据(README 行号)

> L13: **Aqueduct AI Gateway** aims to provide a **simple yet fully-featured** AI gateway you can self-host with **MCP ser
> L23: - Building on top of the **LiteLLM Router SDK** to provide enhanced control and routing capabilities, while avoidin
> L126: - **Model & MCP Access Control** - Admin-approved models and MCP servers with allow/deny rules per org, team, user

## 星数曲线

```mermaid
xychart-beta
    title "TU-Wien-dataLAB/aqueduct 星数(近 5 点)"
    x-axis ["2026-11-21", "2026-12-03", "2026-12-05", "2026-12-09", "2026-12-20"]
    y-axis "stars" 31 --> 36
    line [32, 33, 34, 35, 35]
```

2026-11-21 32 → 2026-12-20 35（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 mid · 依据 README sha `a7c94e2f3fb3` · [字段定义](../../DATASET.md)*
