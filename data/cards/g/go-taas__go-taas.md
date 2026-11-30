# go-taas/go-taas

⭐ 108 · Go · Apache-2.0 · 推送 2026-11-27 · [GitHub](https://github.com/go-taas/go-taas) · [官网](https://go-taas.com) · 组织维护 · 中文 README

**面向企业的 Kubernetes 上 LLM 部署与计量计费平台**

在 Kubernetes 上部署开源大模型并提供 OpenAI 兼容 API 的推理与计费平台：管理员按模型×加速卡类型定价，网关侧对每把 API Key 做令牌计量、凭证记录与结算。含模型目录一键部署、vGPU 切片、路由组与故障转移、批量推理、多租户 RBAC、SSO、用量分析与成本优化建议。前后端控制台分离，网关鉴权/计量/路由以 Wasm 插件运行，微信 SSO 尚未实现。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- OpenAI 兼容推理 API（chat/completions/embeddings），网关侧令牌计量与结算
- HAMI vGPU 切片池：多个小推理任务共调度到单张物理 GPU
- 路由组虚拟模型名，按权重/成本/延迟策略路由并记录实际服务模型
- 模型×卡型价格矩阵、预付/后付账户、发票与自动充值

## 适用场景

- 企业在自建 GPU 集群上向内部 Agent/应用提供计量计费的模型服务
- 多租户隔离管理 API Key、配额与模型授权
- 按令牌用量生成组织/模型维度的账单与成本报表

## 场景标签

`推理引擎` · 领域:训练与推理

## 证据(README 行号)

> L10: **Go TaaS** is an open-source platform for serving and billing large language models on Kubernetes. Administrators 
> L40: |OpenAI-compatible API|`/v1/chat/completions`, `/v1/completions`, and `/v1/embeddings` served by an Envoy-based gat

## 星数曲线

```mermaid
xychart-beta
    title "go-taas/go-taas 星数(近 11 点)"
    x-axis ["2026-10-28", "2026-10-29", "2026-10-31", "2026-11-06", "2026-11-08", "2026-11-16", "2026-11-20", "2026-11-23", "2026-11-25", "2026-11-28", "2026-11-30"]
    y-axis "stars" 95 --> 109
    line [98, 99, 101, 96, 102, 103, 104, 105, 106, 108, 108]
```

2026-10-28 98 → 2026-11-30 108（+10）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-28 · 置信度 high · 依据 README sha `696af2531b29` · [字段定义](../../DATASET.md)*
