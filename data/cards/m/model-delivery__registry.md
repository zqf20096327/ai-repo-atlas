# model-delivery/registry

⭐ 23 · Go · Apache-2.0 · 推送 2026-12-20 · [GitHub](https://github.com/model-delivery/registry) · [官网](https://model.delivery) · 组织维护

**自托管 AI 模型注册表，Hugging Face 客户端可直接下载上传**

一个单二进制文件的自托管模型与数据集注册表，定位类似面向模型文件的 Docker registry/Artifactory。用户可从 Hugging Face 镜像仓库或推送自有仓库，从自己控制的机器上对外提供服务；基于 huggingface_hub 的工具（transformers、diffusers、hf CLI）只需改一个环境变量即可对接。开箱即用无需其他依赖：元数据存 SQLite，模型文件存本地磁盘，大部署可改用 S3 兼容存储。提供镜像、按需缓存、定时同步、令牌访问控制、备份、Prometheus 监控与 Web UI。当前为早期版本，部分功能尚未支持。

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

- 单二进制部署，默认 SQLite + 本地磁盘，无外部依赖
- 兼容 Hugging Face API，客户端改 HF_ENDPOINT 环境变量即可接入
- 支持镜像、pull-through 缓存、多上游回退与定时同步
- SHA-256 内容校验、不可变 revision、S3 兼容存储与令牌访问控制

## 适用场景

- 内网/离线环境下让团队通过自有基础设施下载模型
- 镜像 Hugging Face 仓库以应对上游不可用
- 托管私有模型仓库并配合 HF 工具链上传下载
- 在家庭服务器或树莓派上搭建个人模型仓库

## 场景标签

 · 领域:MLOps/模型基础设施

## 证据(README 行号)

> L3: **A self-hosted registry for AI models and datasets that existing Hugging Face tools can download from and upload to
> L7: Think of a Docker registry or Artifactory, built for model files. Mirror
> L17: It is one binary. Out of the box it needs nothing else: metadata in SQLite,

## 星数曲线

```mermaid
xychart-beta
    title "model-delivery/registry 星数(近 10 点)"
    x-axis ["2026-11-22", "2026-11-23", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-19", "2026-12-20", "2026-12-21"]
    y-axis "stars" 5 --> 24
    line [6, 7, 10, 12, 17, 19, 21, 22, 23, 23]
```

2026-11-22 6 → 2026-12-21 23（+17）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-20 · 置信度 high · 依据 README sha `3b6605219020` · [字段定义](../../DATASET.md)*
