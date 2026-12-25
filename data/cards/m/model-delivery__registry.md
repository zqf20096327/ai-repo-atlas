# model-delivery/registry

⭐ 24 · Go · Apache-2.0 · 推送 2026-12-22 · [GitHub](https://github.com/model-delivery/registry) · [官网](https://model.delivery) · 组织维护

**自托管模型仓库：HF 客户端可下载的模型镜像源**

以单个二进制形式提供的自托管 AI 模型与数据集仓库，定位类似面向模型文件的 Docker registry/Artifactory。通过镜像或推送方式收录仓库，经 Hugging Face 兼容 API 向现有 huggingface_hub 生态客户端（transformers、diffusers、hf CLI）提供下载与上传，仅需设置 HF_ENDPOINT 环境变量。默认元数据存 SQLite、文件存磁盘，大部署可换 S3 兼容存储；支持按调度跟随上游更新、pull-through 缓存、SHA-256 内容校验、令牌访问控制、备份、Prometheus 指标与内置 Web UI。README 标注为早期版本，列有不支持功能清单与兼容性表。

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

- 单二进制、开箱即用：默认 SQLite 元数据+磁盘存储，可切换 S3 兼容桶
- Hugging Face 兼容 API：改一个 HF_ENDPOINT 环境变量即可被现有客户端使用
- 镜像/跟随上游、pull-through 缓存、多上游故障转移与命名空间限定
- SHA-256 内容校验、不可变 revision、快照备份、Prometheus 指标与内置 Web UI

## 适用场景

- 把 Hugging Face 仓库镜像到自己的服务器供内网环境下载
- 离线/气隙网络中向现有 HF 客户端提供模型与数据集
- 为 CI 和集群在 Hugging Face 前架一层按需缓存的代理
- 托管并分发自己训练的模型仓库，配令牌访问控制

## 场景标签

 · 领域:MLOps/模型分发基础设施

## 证据(README 行号)

> L3: **A self-hosted registry for AI models and datasets that existing Hugging Face tools can download from and upload to
> L7: Think of a Docker registry or Artifactory, built for model files. Mirror
> L22: > **Status: early release.** Downloading, uploading, mirroring, pull-through

## 星数曲线

```mermaid
xychart-beta
    title "model-delivery/registry 星数(近 10 点)"
    x-axis ["2026-11-26", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-19", "2026-12-20", "2026-12-22", "2026-12-25"]
    y-axis "stars" 6 --> 25
    line [7, 10, 12, 17, 19, 21, 22, 23, 24, 24]
```

2026-11-26 7 → 2026-12-25 24（+17）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-21 · 置信度 high · 依据 README sha `a81cbca29303` · [字段定义](../../DATASET.md)*
