# go-taas/go-taas

⭐ 109 · Go · Apache-2.0 · 推送 2026-12-04 · [GitHub](https://github.com/go-taas/go-taas) · [官网](https://go-taas.com) · 组织维护 · 中文 README

**Kubernetes 上的开源 LLM 推理与计量计费平台**

面向 AI agent 与应用的 LLM 推理与计量/计费平台，构建于 Kubernetes：管理员注册并部署开源模型（Qwen、DeepSeek、LLaMA 等）到异构加速卡，按模型×卡型定价；租户与 SDK 经 OpenAI 兼容 API 消费，网关在 Wasm 插件中完成认证与 token 计量，按 API Key 结算。含端用户与管理员双控制台、vGPU 切片池、路由策略、批量推理、多集群管理与故障自恢复。声明基于 Docker Compose 栈的端到端测试套件；微信 SSO provider 未实现。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- OpenAI 兼容 API（chat/completions、completions、embeddings），认证/计量/路由在 Envoy Wasm 插件内运行
- 模型×卡型价格矩阵，token 计量以防篡改凭证记录并异步结算
- 基于 HAMi 的 vGPU 切片池，多小推理任务共调度单卡
- 路由组虚拟模型名与加权/成本/延迟优先策略，响应记录实际服务模型

## 适用场景

- 在企业 Kubernetes 集群中统一部署与定价多个开源 LLM
- 为租户提供带计量计费的 OpenAI 兼容 API 网关
- 按组织做配额、模型授权与用量成本分析
- 多集群注册与推理工作负载跨集群路由

## 场景标签

`推理引擎` `模型网关` · 领域:Agent 开发

## 证据(README 行号)

> L10: **Go TaaS** is an open-source platform for serving and billing large language models on Kubernetes. Administrators 
> L40: |OpenAI-compatible API|`/v1/chat/completions`, `/v1/completions`, and `/v1/embeddings` served by an Envoy-based gat

## 星数曲线

```mermaid
xychart-beta
    title "go-taas/go-taas 星数(近 9 点)"
    x-axis ["2026-11-07", "2026-11-08", "2026-11-16", "2026-11-20", "2026-11-23", "2026-11-25", "2026-11-28", "2026-12-05", "2026-12-07"]
    y-axis "stars" 95 --> 110
    line [96, 102, 103, 104, 105, 106, 108, 109, 109]
```

2026-11-07 96 → 2026-12-07 109（+13）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-05 · 置信度 high · 依据 README sha `e13b86980fb9` · [字段定义](../../DATASET.md)*
