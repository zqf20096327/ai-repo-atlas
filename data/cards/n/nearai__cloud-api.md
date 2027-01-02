# nearai/cloud-api

⭐ 21 · Rust · NOASSERTION · 推送 2026-12-31 · [GitHub](https://github.com/nearai/cloud-api) · [官网](https://cloud.near.ai) · 组织维护

**TEE 可验证私有 AI 推理的 OpenAI 兼容云 API**

以 Rust 编写的云 API 服务，为 AI 模型推理与组织管理提供 OpenAI 兼容接口，是 cloud.near.ai 背后的服务。支持 Docker Compose 一键启动或 make dev 本地运行于 3000 端口；提供 /v1/responses 等端点，响应为无状态设计，拒绝 store:true，客户端需自行携带推理历史并回放工具调用结果。集成测试需运行中的 vLLM 实例；账户、计费等管理端点已迁移至 cloud-platform 并返回 410。采用 PolyForm Strict 1.0.0 许可。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- OpenAI 兼容的 Responses 推理端点，支持流式、推理、语法约束与命名空间工具声明
- 无状态响应设计：不保留响应/条目历史，客户端自行回放 function/custom 工具调用
- TEE 可验证推理，为 cloud.near.ai 提供后端
- cargo-audit 自动安全审计与 Dependabot 每周依赖更新

## 适用场景

- 自托管需要隐私验证的 LLM 推理服务
- 为现有 OpenAI SDK 客户端切换到私有推理后端
- 本地开发调试 NEAR AI 平台的推理接入

## 场景标签

`推理引擎` · 领域:训练与推理

## 证据(README 行号)

> L3: A Rust-based cloud API for AI model inference and organization administration. Part of the NEAR AI platform alongsid
> L113: canonical `openai/` models use one native provider Responses inference; other

## 星数曲线

```mermaid
xychart-beta
    title "nearai/cloud-api 星数(近 6 点)"
    x-axis ["2026-12-04", "2026-12-06", "2026-12-13", "2026-12-24", "2026-12-31", "2027-01-02"]
    y-axis "stars" 16 --> 22
    line [17, 18, 19, 20, 21, 21]
```

2026-12-04 17 → 2027-01-02 21（+4）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-21 · 置信度 high · 依据 README sha `30566197b165` · [字段定义](../../DATASET.md)*
