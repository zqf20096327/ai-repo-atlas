# model-delivery/registry

⭐ 28 · Go · Apache-2.0 · 推送 2026-12-31 · [GitHub](https://github.com/model-delivery/registry) · [官网](https://model.delivery) · 组织维护

**自托管的 Hugging Face 模型/数据集镜像仓库，供现有 HF 工具读写**

用 Go 编写的单一二进制，提供 Hugging Face 兼容 API：设置 HF_ENDPOINT 后，huggingface_hub、transformers、diffusers、hf CLI 等现有工具可直接从中下载和上传模型与数据集。支持镜像指定 revision、按需 pull-through 缓存、定时跟进上游、多上游容灾、私有/gated 仓库（HF token）、SHA-256 校验与不可变 revision。元数据存 SQLite、文件存本地磁盘或 S3 兼容桶，带 Web UI、token 访问控制、备份与 Prometheus 监控端点。README 注明为 early release，并列有不支持功能清单与兼容表。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 单一 Go 二进制，开箱仅需 SQLite 与磁盘，大部署可换 S3 兼容桶
- 镜像/缓存/推送模型与数据集，客户端仅需设置 HF_ENDPOINT 环境变量
- SHA-256 校验、revision 不可变、无外网环境下可服务（air-gapped）
- 提供 Docker、Homebrew、Scoop、Helm、go install 等多种安装方式

## 适用场景

- 在无外网/隔离网络中向训练与推理作业提供模型下载
- 为 CI 和集群前置一个 HF pull-through 缓存代理
- 托管团队自有的私有模型与数据集仓库
- 规避上游故障、限流或仓库下线对构建的影响

## 场景标签

 · 领域:MLOps/模型基础设施

## 证据(README 行号)

> L7: **A self-hosted registry and Hugging Face mirror for AI models and datasets. Existing Hugging Face tools download fr
> L13: machine you control. Tools built on `huggingface_hub` (`transformers`,
> L155: - **To existing clients**, through the Hugging Face compatible API,

## 星数曲线

```mermaid
xychart-beta
    title "model-delivery/registry 星数(近 13 点)"
    x-axis ["2026-12-03", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-19", "2026-12-20", "2026-12-22", "2026-12-27", "2026-12-28", "2026-12-30", "2027-01-01"]
    y-axis "stars" 5 --> 30
    line [7, 10, 12, 17, 19, 21, 22, 23, 24, 25, 26, 28, 28]
```

2026-12-03 7 → 2027-01-01 28（+21）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-25 · 置信度 high · 依据 README sha `73ac8f77454b` · [字段定义](../../DATASET.md)*
