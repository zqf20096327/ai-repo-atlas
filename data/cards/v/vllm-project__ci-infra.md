# vllm-project/ci-infra

⭐ 70 · Python · Apache-2.0 · 推送 2026-12-16 · [GitHub](https://github.com/vllm-project/ci-infra) · 组织维护

**vLLM 持续集成与性能基准的基础设施仓库**

为 vLLM 项目提供持续集成与性能基准测试基础设施：基于 Buildkite 的流水线生成器从 vLLM 仓库的 YAML 步骤定义动态生成 CI 流水线，配套 AMD/Intel 引导脚本处理差异检测、docs-only 跳过、预编译轮子复用；提供 AMD ROCm/AITER nightly 测试模板、Kubernetes 上的 Buildkite Agent Stack 部署（Helm）、多层缓存策略（ECR Docker 层缓存、预热 AMI、sccache S3 缓存）。基础设施配置（Terraform/AWS/GCP）维护在需维护者权限的私有仓库 ci-infra-private。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- Python 流水线生成器：读取 vLLM 仓库 YAML 步骤定义并转换为 Buildkite YAML
- 覆盖 CPU/GPU/Intel/AMD 多种设备队列（L4、A100、H100、H200、B200、GH200、NPU、MI250 等）
- 多层缓存：ECR Docker 层缓存回退链、每日预热 AMI、S3 sccache、预编译轮子
- diff 检测、docs-only 跳过与 run-all 触发的智能测试筛选

## 适用场景

- 为 vLLM 仓库的提交与 PR 动态生成 CI 测试流水线
- 在多种 GPU/加速器硬件上调度 AMD/CUDA/Intel 测试
- 通过预热 AMI 与缓存策略加速 CI 构建过程

## 场景标签

`MLOps` · 领域:训练与推理

## 证据(README 行号)

> L3: Bootstrap scripts, pipeline generation, and test selection for vLLM's continuous integration pipeline, built on Buil
> L42: A Python tool (`buildkite/pipeline_generator/`) that reads step definitions from YAML files in the vLLM repo (e.g. 

## 星数曲线

```mermaid
xychart-beta
    title "vllm-project/ci-infra 星数(近 7 点)"
    x-axis ["2026-11-18", "2026-11-19", "2026-11-26", "2026-12-09", "2026-12-10", "2026-12-13", "2026-12-17"]
    y-axis "stars" 63 --> 71
    line [64, 65, 66, 68, 69, 70, 70]
```

2026-11-18 64 → 2026-12-17 70（+6）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 mid · 依据 README sha `c9762c440725` · [字段定义](../../DATASET.md)*
