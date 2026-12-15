# rkv0id/alsoran

⭐ 3 · Rust · Apache-2.0 · 推送 2026-12-12 · [GitHub](https://github.com/rkv0id/alsoran) · 个人维护

**个人 homelab 用的轻量实验跟踪服务**

由一个 Rust 服务、Postgres 和可选 S3 存储组成的自托管实验跟踪器：训练脚本通过 Python SDK（Rust crate 与 JSON Lines HTTP API 亦可）按步发送指标、直方图、文件与笔记，Web 界面提供曲线图、分布、变体对比、配置搜索视图，运行期间每五秒自动刷新。日志先写本地文件再后台发送，跟踪器不可达时不影响训练，事后可用 replay 重传。无账号体系，需置于私有网络；文件功能需另配 S3。明确不做排名、告警与生产监控。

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

- Python/Rust/HTTP 三种方式写入，断线先落本地文件、后台重传不阻塞训练
- 自动记录 git commit/diff、host、OS、CPU、NVIDIA 卡与 torch/jax/numpy 版本
- 变体级表格自动均值与基线差值，配置差异搜索视图
- EMA 与 TensorBoard 数值一致，曲线支持平滑、log 轴与共享缩放

## 适用场景

- homelab 里自托管跟踪训练实验的曲线与配置
- 网格/随机/优化器搜索时按变体对比各 trial
- 训练中断后用 replay 补传本地缓存的指标

## 场景标签

`MLOps` · 领域:训练与推理

## 证据(README 行号)

> L3: A very light experiment tracker for one homelab. One small Rust service, Postgres for records,
> L76: |`run.log(step, loss=0.3, acc=0.9)`|One point on each curve. Names that are not Python names go in a dict: `run.log
> L176: on port 8080, answers `ok` at `/healthz`, and stops on the signal Docker and Kubernetes send.

## 星数曲线

```mermaid
xychart-beta
    title "rkv0id/alsoran 星数(近 2 点)"
    x-axis ["2026-12-14", "2026-12-15"]
    y-axis "stars" 2 --> 4
    line [3, 3]
```

2026-12-14 3 → 2026-12-15 3（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-15 · 置信度 high · 依据 README sha `644d5c7f7d82` · [字段定义](../../DATASET.md)*
