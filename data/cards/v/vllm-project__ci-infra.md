# vllm-project/ci-infra

⭐ 66 · Python · Apache-2.0 · 推送 2026-11-29 · [GitHub](https://github.com/vllm-project/ci-infra) · 组织维护

**为 vLLM 项目 CI 与性能基准提供基础设施代码**

托管 vLLM 持续集成所需的引导脚本、流水线生成与测试选择逻辑，基于 Buildkite 构建。核心机制：提交触发 webhook 后，Python 流水线生成器读取 vLLM 仓库 YAML 步骤定义，转换为 Buildkite 配置并按改动文件做智能测试过滤；AMD/Intel 引导脚本支持 docs-only 跳过、关键文件触发全量测试与预编译 wheel 复用。缓存层包括 Docker 层缓存、预热 AMI、sccache 与预编译 wheel。Terraform 基础设施配置维护在私有仓库，需维护者权限。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- Python 流水线生成器：读取 YAML 步骤定义并按改动做测试选择过滤
- 支持 CPU/GPU/TPU/NPU 等多种设备类型队列（L4、A100、H100、B200、GH200、Ascend NPU、AMD MI 系列）
- 多层缓存：Docker 层缓存回退链、每日预热 AMI、S3 sccache、预编译 wheel
- AMD/Intel 引导脚本处理 diff 检测、docs-only 跳过与 run-all 触发

## 适用场景

- 为 vLLM 仓库配置按改动自动选择测试的 CI 流水线
- 接入新的自建硬件节点到 Buildkite CI 队列
- 复用预热镜像与预编译 wheel 缩短 CI 构建时间
- 维护 AMD/ROCm 与 Intel 平台的每日测试流水线

## 场景标签

 · 领域:开发工具/CI 基础设施

## 证据(README 行号)

> L1: # vLLM CI Infrastructure
> L3: Bootstrap scripts, pipeline generation, and test selection for vLLM's continuous integration pipeline, built on Buil
> L27: When a commit is pushed to the vLLM repository, a Buildkite webhook triggers a new build. The pipeline is dynamical

## 星数曲线

```mermaid
xychart-beta
    title "vllm-project/ci-infra 星数(近 8 点)"
    x-axis ["2026-10-28", "2026-10-29", "2026-10-30", "2026-11-06", "2026-11-08", "2026-11-19", "2026-11-26", "2026-11-30"]
    y-axis "stars" 60 --> 67
    line [61, 62, 63, 61, 64, 65, 66, 66]
```

2026-10-28 61 → 2026-11-30 66（+5）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-29 · 置信度 mid · 依据 README sha `56b70b897282` · [字段定义](../../DATASET.md)*
