# huggingface/hf-containers

⭐ 24 · Rust · Apache-2.0 · 推送 2026-12-14 · [GitHub](https://github.com/huggingface/hf-containers) · 组织维护

**HF 容器镜像仓库 CLI 扩展：构建、推送、拉取、运行镜像**

Hugging Face 官方 `hf` CLI 的扩展，面向 cr.hf.co 镜像仓库提供 build/push/pull/run 命令。镜像保持标准 OCI 格式，可与 docker push/pull 互操作。速度机制：层以未压缩 tar 存储，经 Xet 逐块去重；不使用 gzip；数据在本地与 Xet 间多连接直传。实现上是一个驱动 Docker 的 Python CLI，工作在 Rust 编写的 helper 容器中执行。要求 Docker 使用 containerd 镜像存储，不支持 Windows；曾用名 hf container / hf image。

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

- 镜像保持纯 OCI 格式，与 docker push/pull 双向互操作
- 层以未压缩 tar 存储并由 Xet 逐块去重，变更仅上传差异部分
- Python CLI 驱动 Docker，实际工作在 Rust helper 容器内执行
- HF token 仅经 stdin 传递，不落入命令行、环境或日志

## 适用场景

- 将 Dockerfile 构建的镜像推送到 cr.hf.co 仓库
- 在 Hugging Face 仓库与 Docker 本地镜像存储间搬运镜像
- 多版本镜像迭代时减少重复层的上传与下载量

## 场景标签

 · 领域:开发运维/容器工具

## 证据(README 行号)

> L3: Fast build, push, pull and run of container images on the Hugging Face registry (`cr.hf.co`), as
> L49: `hf containers` is a small Python CLI that drives `docker`. The work runs in a helper container next

## 星数曲线

```mermaid
xychart-beta
    title "huggingface/hf-containers 星数(近 9 点)"
    x-axis ["2026-12-05", "2026-12-06", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-14", "2026-12-15", "2026-12-18", "2026-12-19"]
    y-axis "stars" 12 --> 25
    line [13, 15, 18, 20, 21, 22, 23, 24, 24]
```

2026-12-05 13 → 2026-12-19 24（+11）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-05 · 置信度 low · 依据 README sha `e2c94522604b` · [字段定义](../../DATASET.md)*
