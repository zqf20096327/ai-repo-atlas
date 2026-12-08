# kennss/SiliconScope

⭐ 1,052 · Swift · MIT · 推送 2026-12-05 · [GitHub](https://github.com/kennss/SiliconScope) · [官网](https://siliconscope.calidalab.ai/) · 个人维护

**Apple Silicon 无 sudo 系统监视器，含 ANE/内存带宽追踪**

原生 SwiftUI 的 macOS 系统监视工具，提供仪表盘与菜单栏套件，无需 sudo 读取 Apple Silicon 特有指标：ANE (Neural Engine) 活动与内存带宽、Media Engine 编解码流量、E/P 核拆分、每进程功耗与 Neural-Engine 内存占用、按芯片代际策划的 SMC 传感器键（M1–M5）。支持录制回放指标（.ssrec）、Fleet 多机监控（远程 Mac/Linux GPU 盒/云服务器经 TLS 配对接入）。要求 macOS 14+ 与 Apple Silicon，预发布版 macOS 不支持。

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

- 无 sudo 追踪 ANE、Media Engine 与内存带宽（按引擎拆分 GB/s）
- AI Workload 视图：带宽受限/算力受限/热节流/内存压力分类器
- 每进程 Neural-Engine 内存与功耗（IPC、瓦数）的 Inspector
- Fleet 多机监控：mDNS 自动发现、TLS 加密令牌认证与证书固定

## 适用场景

- 本地跑 LLM 时查看瓶颈在带宽、算力还是热节流
- 监控哪款应用在占用 Neural Engine 及其内存
- 用菜单栏实时盯 CPU/GPU/传感器/电池等任意指标
- 从一台 Mac 同时查看远程 Mac、Linux GPU 盒与云服务器的状态

## 场景标签

 · 领域:系统工具/硬件监控

## 证据(README 行号)

> L13: A **sudoless Apple Silicon system monitor** — a native SwiftUI dashboard **and** a full
> L204: - **AI Workload view** — a bottleneck classifier (*bandwidth-bound* / *compute-bound* /
> L206:  ceiling — answers "what's limiting my local LLM right now?"

## 星数曲线

```mermaid
xychart-beta
    title "kennss/SiliconScope 星数(近 16 点)"
    x-axis ["2026-11-08", "2026-11-10", "2026-11-11", "2026-11-12", "2026-11-14", "2026-11-21", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-05", "2026-12-07", "2026-12-08"]
    y-axis "stars" 1015 --> 1056
    line [1018, 1021, 1022, 1023, 1024, 1026, 1031, 1035, 1042, 1043, 1044, 1043, 1046, 1051, 1053, 1053]
```

2026-11-08 1,018 → 2026-12-08 1,053（+35）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-06 · 置信度 high · 依据 README sha `cea5d0318bc9` · [字段定义](../../DATASET.md)*
