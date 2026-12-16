# kennss/SiliconScope

⭐ 1,059 · Swift · MIT · 推送 2026-12-15 · [GitHub](https://github.com/kennss/SiliconScope) · [官网](https://siliconscope.calidalab.ai/) · 个人维护

**Apple Silicon 无 sudo 系统监视器，可追踪 ANE/媒体引擎**

基于 SwiftUI 的 Apple Silicon 系统监视器，提供原生 GUI 仪表盘与菜单栏套件，追踪 CPU/GPU/ANE/媒体引擎/内存带宽等指标，全程无需 sudo。3.0 加入逐进程指标检查器与指标录制回放（.ssrec）；4.0 加入 Fleet 远程监控，通过在远程机器运行 agent（mDNS 发现、TLS 与令牌认证）将 Mac/Linux/云主机汇入同一仪表盘。另含 AI 负载瓶颈分类器与本地模型 tok/s 基准。要求 macOS 14+ 且为 Apple Silicon，不支持的预发布 macOS。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- ANE（神经引擎）、Media Engine 与内存带宽的实时追踪
- 逐进程检查器：IPC、每进程功耗与 Neural-Engine 内存占用
- 指标录制回放（.ssrec）与 AI 负载瓶颈分类器
- Fleet 远程监控：Linux GPU 机器显示 Ollama 模型与 ComfyUI 队列

## 适用场景

- 查看本地 LLM 推理时是带宽受限还是计算受限
- 为 macOS 菜单栏配置任意指标的实时显示
- 在多台 Mac/Linux/云主机上集中查看系统状态
- 回放并定位已经过去的性能尖峰

## 场景标签

 · 领域:系统监控/开发运维工具

## 证据(README 行号)

> L15: A **sudoless Apple Silicon system monitor** — a native SwiftUI dashboard **and** a full
> L206: - **AI Workload view** — a bottleneck classifier (*bandwidth-bound* / *compute-bound* /
> L213: - **Memory bandwidth** — CPU / GPU / Media / ANE / total GB/s (the local-LLM bottleneck signal)

## 星数曲线

```mermaid
xychart-beta
    title "kennss/SiliconScope 星数(近 16 点)"
    x-axis ["2026-11-17", "2026-11-21", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-05", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-15", "2026-12-16"]
    y-axis "stars" 1021 --> 1062
    line [1024, 1026, 1031, 1035, 1042, 1043, 1044, 1043, 1046, 1051, 1053, 1052, 1054, 1055, 1056, 1059]
```

2026-11-17 1,024 → 2026-12-16 1,059（+35）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-15 · 置信度 high · 依据 README sha `a99881622f84` · [字段定义](../../DATASET.md)*
