# intel/inference-toolkit

⭐ 12 · Python · Apache-2.0 · 推送 2026-12-24 · [GitHub](https://github.com/intel/inference-toolkit) · 组织维护

**面向 Intel CPU/GPU 的企业级 Kubernetes LLM 服务部署工具包**

由 Ansible roles 与 CLI 组成的模型服务栈安装包，需由 Toolkit Manager 克隆并运行，不可独立使用。功能包括部署 KServe、vLLM/OVMS 推理引擎、边缘与集群内双网关、Keycloak 认证、可选 LiteLLM 虚拟密钥与 Langfuse 追踪；model-manager CLI 可从 Hugging Face 拉取模型并在 Xeon CPU 上做 NUMA 感知核绑定后暴露 OpenAI 兼容端点。运行依赖 Toolkit Manager 提供的 Kubernetes 集群、存储与网关组件，首次安装可达一小时。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 一条命令将 Hugging Face 模型部署为 OpenAI 兼容端点
- 双推理引擎：vLLM（Xeon/Arc GPU）与 OpenVINO Model Server
- NUMA 感知 CPU 核绑定与节点 CPU 容量校验
- 内置认证（Keycloak JWT / LiteLLM 虚拟密钥）与请求追踪（Langfuse）

## 适用场景

- 在 Intel Xeon 或 Arc GPU 集群上批量提供 LLM 服务
- 为已有 OpenAI SDK 应用接入私有模型端点
- 按模型目录统一管理部署、更新与下线

## 场景标签

`推理引擎` `模型网关` · 领域:Agent 开发

## 证据(README 行号)

> L9: Runtimes: vLLM · OVMS
> L31: The Ansible roles here deploy the serving infrastructure itself: KServe for the model CRDs, an in-cluster AI gatewa

## 星数曲线

```mermaid
xychart-beta
    title "intel/inference-toolkit 星数(近 4 点)"
    x-axis ["2026-12-03", "2026-12-05", "2026-12-31", "2027-01-02"]
    y-axis "stars" 9 --> 13
    line [10, 11, 12, 12]
```

2026-12-03 10 → 2027-01-02 12（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-03 · 置信度 high · 依据 README sha `78c82c1ea300` · [字段定义](../../DATASET.md)*
