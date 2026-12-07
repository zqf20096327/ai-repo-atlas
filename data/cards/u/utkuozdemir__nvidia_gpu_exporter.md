# utkuozdemir/nvidia_gpu_exporter

⭐ 1,607 · Go · MIT · 推送 2026-12-06 · [GitHub](https://github.com/utkuozdemir/nvidia_gpu_exporter) · 个人维护

**把 NVIDIA GPU 指标导出为 Prometheus 监控数据的采集器**

一个 Prometheus exporter，通过 NVML 驱动库或 nvidia-smi 子进程两种后端采集 NVIDIA GPU 的利用率、显存、功耗、温度、时钟、ECC 错误、编解码器统计等指标，以 nvidia_smi_* 指标暴露；支持把每进程 GPU 用量归因到容器、systemd 服务和 MIG 实例，并可结合 Slurm 作业文件导出作业标签。提供 demo 合成后端供无 GPU 环境验证，附两个官方 Grafana 面板。以单二进制、Docker 镜像、Helm chart 与系统包形式分发，覆盖 Linux/Windows/macOS。维护者声明这是业余时间维护的副项目。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- NVML 进程内采集与 nvidia-smi 子进程双后端，共享同一指标 schema
- 按进程归因 GPU 用量到 Docker/containerd/systemd 服务及 MIG 实例
- 提供 demo 合成后端，无 GPU/驱动即可输出全量 NVML 指标
- 两个官方 Grafana 面板与 Helm chart 一键部署

## 适用场景

- 在 Kubernetes 或 Slurm/HPC 节点上统一采集 GPU 指标并告警
- 按命名空间/Pod 聚合每个进程的 GPU 显存与利用率
- 通过 ssh 包装命令远程监控另一台主机的 GPU

## 场景标签

 · 领域:可观测性/基础设施监控

## 证据(README 行号)

> L17: Prometheus exporter for NVIDIA GPUs, reading metrics directly from the NVIDIA driver library (NVML) or through `nvi
> L26: The exporter collects utilization, memory, power, thermals, clocks, throttling reasons, ECC errors, encoder/decoder
> L51: The exporter can report GPU memory and (on non-MIG GPUs) engine utilization per process. It can also tie each proce

## 星数曲线

```mermaid
xychart-beta
    title "utkuozdemir/nvidia_gpu_exporter 星数(近 18 点)"
    x-axis ["2026-11-07", "2026-11-08", "2026-11-10", "2026-11-12", "2026-11-13", "2026-11-14", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-21", "2026-11-23", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-07"]
    y-axis "stars" 1569 --> 1610
    line [1572, 1582, 1586, 1587, 1588, 1589, 1590, 1592, 1593, 1597, 1599, 1600, 1601, 1603, 1605, 1606, 1607, 1607]
```

2026-11-07 1,572 → 2026-12-07 1,607（+35）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-06 · 置信度 mid · 依据 README sha `76d1afb76f2e` · [字段定义](../../DATASET.md)*
