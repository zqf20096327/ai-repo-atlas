# huggingface/hf-containers

⭐ 26 · Rust · Apache-2.0 · 推送 2026-12-14 · [GitHub](https://github.com/huggingface/hf-containers) · 组织维护

**HF CLI 扩展：在 Hugging Face 镜像仓库快速构建/推送/拉取/运行容器镜像**

作为 hf CLI 扩展提供的 Python 容器工具，对接 Hugging Face 镜像仓库 cr.hf.co，提供镜像的创建、构建、推送、拉取与运行命令。镜像保持纯 OCI 格式，可与 docker push/pull 互通。速度机制包括未压缩 tar 层配合 Xet 逐块去重、免 gzip 传输、多连接直传、推拉经 containerd。也支持在 Hugging Face Job 中无 Docker 构建（Kaniko）与 copy。绝大多数命令依赖 Docker（containerd image store），不支持 classic graphdriver 与 Windows。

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

- 镜像保持纯 OCI，与 docker push/pull 双向互通
- 未压缩 tar 层经 Xet 逐块去重，变更 100MB 的 2GB 层只上传约 100MB
- build --job 用 Kaniko 在 Hugging Face Job 中无 Docker 构建
- push --preserve-digests 保持 digest 一致，签名与按 digest 固定继续有效

## 适用场景

- 将模型或应用的 Dockerfile 构建并推送到 cr.hf.co 仓库
- 在无本地 Docker 的环境通过 Hugging Face Job 构建镜像
- 从 CI 或集群拉取 HF 仓库中的 OCI 镜像

## 场景标签

 · 领域:开发工具/容器镜像基础设施

## 证据(README 行号)

> L3: Fast build, push, pull and run of container images on the Hugging Face registry (`cr.hf.co`), as
> L4: an `hf` CLI extension.

## 星数曲线

```mermaid
xychart-beta
    title "huggingface/hf-containers 星数(近 11 点)"
    x-axis ["2026-12-05", "2026-12-06", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-14", "2026-12-15", "2026-12-18", "2026-12-25", "2026-12-31", "2027-01-02"]
    y-axis "stars" 12 --> 27
    line [13, 15, 18, 20, 21, 22, 23, 24, 25, 26, 26]
```

2026-12-05 13 → 2027-01-02 26（+13）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-20 · 置信度 mid · 依据 README sha `57f486b93897` · [字段定义](../../DATASET.md)*
