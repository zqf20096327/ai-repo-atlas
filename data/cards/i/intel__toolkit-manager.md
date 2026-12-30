# intel/toolkit-manager

⭐ 15 · Python · Apache-2.0 · 推送 2026-12-29 · [GitHub](https://github.com/intel/toolkit-manager) · 组织维护

**给企业在 Intel 平台一键部署 Kubernetes 上 OpenAI 兼容 LLM 推理栈**

一个以 shell 安装脚本 `toolkit_manager.sh` 为入口的部署管理平台，按分层架构在裸机上构建 Kubernetes AI 栈：第 1 层用 Kubespray 建 Kubernetes 集群与存储，第 2 层安装 Envoy Gateway、Keycloak 认证、cert-manager、Grafana/Prometheus/Loki/Tempo 可观测组件，第 3 层经 KServe 与 vLLM/OpenVINO Model Server 提供 OpenAI 兼容 API 的模型服务，第 4 层可选部署 RAG 聊天或带沙箱与 LiteLLM 虚拟密钥的 Agent 工具包。面向 Intel Xeon/Arc 硬件，需 sudo、至少 32 核/64GB 内存/300GB 磁盘。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `None` |  |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 分层安装目标（infrastructure/platform/inference/chatbot/agent-toolkit）自动安装下层依赖
- 模型服务统一收口到 OpenAI 兼容 API，需 Keycloak 令牌或 LiteLLM 虚拟密钥认证
- model-manager 命令一键部署/移除模型，Grafana 按引擎出仪表盘
- 支持多机集群、BYO 集群、OpenShift 及 NUMA CPU 绑核调优

## 适用场景

- 在 Intel Xeon 服务器上从零搭建可扩展的 LLM 推理端点
- 为企业内部部署带 RAG 的文档问答聊天机器人
- 给多个 Agent 分配独立虚拟密钥并追踪调用链
- 搭建自带认证、监控与日志的生产级模型服务平台

## 场景标签

`推理引擎` `MLOps` `聊天机器人` `RAG` · 领域:对话与助手

## 证据(README 行号)

> L20: Toolkit Manager wires these together in a pre-integrated, customizable Kubernetes stack optimized for Intel® platfo
> L32: |3|**Intel® Inference Toolkit**|Serves models behind one OpenAI-compatible API|Envoy AI Gateway, KServe, vLLM / Ope

## 星数曲线

```mermaid
xychart-beta
    title "intel/toolkit-manager 星数(近 4 点)"
    x-axis ["2026-12-01", "2026-12-03", "2026-12-05", "2026-12-30"]
    y-axis "stars" 12 --> 16
    line [13, 14, 15, 15]
```

2026-12-01 13 → 2026-12-30 15（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-29 · 置信度 high · 依据 README sha `27e65f324a02` · [字段定义](../../DATASET.md)*
