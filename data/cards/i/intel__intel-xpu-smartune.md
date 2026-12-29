# intel/intel-xpu-smartune

⭐ 15 · Python · Apache-2.0 · 推送 2026-12-24 · [GitHub](https://github.com/intel/intel-xpu-smartune) · 组织维护

**AI NAS 平台的资源监控与系统调优工具集**

面向在单机上同时运行 AI 推理、媒体转码、备份与文件共享的 AI NAS 平台，提供浏览器仪表盘：基于 PSI 的系统/磁盘/网络压力监测，压力升高时按优先级通过 cgroup 自动限制低优先级应用的 CPU、内存、磁盘与网络并在缓解后逐级恢复，不修改或不重启应用；另含 OpenVINO/GenAI 模型基准测试、事件时间线诊断、告警与可导出报告。从源码脚本启动，也支持 systemd 服务与 Debian 包安装。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 实时仪表盘显示 CPU/内存/磁盘/网络/Intel GPU/NPU 使用与压力分级
- 压力触发时按优先级自动限制应用资源并在缓解后恢复，无需重启应用
- 下载 AI 模型并用 OpenVINO/GenAI 本机基准测试，支持代理与 HuggingFace 镜像/token
- 诊断时间线、告警建议、自定义规则与 REST API

## 适用场景

- NAS 上 AI 推理与备份、转码争抢资源时自动限流低优先级应用
- 统一监控整机硬件与各进程的长期资源趋势
- 在本机对不同 AI 模型做基准测试并比较负载影响
- 排查系统事件并生成诊断报告

## 场景标签

`模型评测` · 领域:评测与运维

## 证据(README 行号)

> L13: Intel XPU SmarTune is a collection of platform tools and services designed to
> L18: An AI NAS often runs AI inference alongside media transcoding, backups, and
> L35: - Under pressure, automatically limits CPU, memory, disk, and network for low-priority apps, and restores them step

## 星数曲线

```mermaid
xychart-beta
    title "intel/intel-xpu-smartune 星数(近 4 点)"
    x-axis ["2026-11-30", "2026-12-16", "2026-12-18", "2026-12-29"]
    y-axis "stars" 12 --> 16
    line [13, 14, 15, 15]
```

2026-11-30 13 → 2026-12-29 15（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-29 · 置信度 high · 依据 README sha `12a0a736596b` · [字段定义](../../DATASET.md)*
