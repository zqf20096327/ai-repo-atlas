# model-delivery/registry

⭐ 28 · Go · Apache-2.0 · 推送 2026-12-31 · [GitHub](https://github.com/model-delivery/registry) · [官网](https://model.delivery) · 组织维护

**自托管 Hugging Face 模型镜像与注册表，供内网/离线分发**

用 Go 编写的单二进制自托管注册表：从 Hugging Face 镜像仓库或推送自有模型与数据集，通过设置 HF_ENDPOINT 让 huggingface_hub、transformers、diffusers 与 hf CLI 等现有工具直接读写。内置 SQLite 元数据与磁盘存储，大部署可接 S3 兼容桶；支持拉取缓存、多上游、按 SHA-256 校验、不可变 revision、令牌访问控制、备份与 Prometheus 监控，附 Web UI。面向需要内网/离线分发模型文件的团队。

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

- 单 Go 二进制，开箱即用，SQLite+磁盘即可运行
- 通过 HF_ENDPOINT 环境变量兼容 huggingface_hub 与 hf CLI
- 支持镜像、按需缓存、定时跟随上游更新与多上游列表
- SHA-256 逐文件校验、不可变 revision、S3 兼容存储与备份

## 适用场景

- 内网或气隙环境向构建、训练与推理服务分发模型
- 为 CI 与集群在 Hugging Face 前架设拉取缓存
- 托管团队自有的模型与数据集仓库

## 场景标签

`MLOps` · 领域:训练与推理

## 证据(README 行号)

> L7: **A self-hosted registry and Hugging Face mirror for AI models and datasets. Existing Hugging Face tools download fr
> L11: Think of a Docker registry or Artifactory, built for model files. Mirror
> L13: machine you control. Tools built on `huggingface_hub` (`transformers`,

## 星数曲线

```mermaid
xychart-beta
    title "model-delivery/registry 星数(近 13 点)"
    x-axis ["2026-12-04", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-19", "2026-12-20", "2026-12-22", "2026-12-27", "2026-12-28", "2026-12-30", "2027-01-02"]
    y-axis "stars" 5 --> 30
    line [7, 10, 12, 17, 19, 21, 22, 23, 24, 25, 26, 28, 28]
```

2026-12-04 7 → 2027-01-02 28（+21）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-02 · 置信度 high · 依据 README sha `ce06c0559690` · [字段定义](../../DATASET.md)*
