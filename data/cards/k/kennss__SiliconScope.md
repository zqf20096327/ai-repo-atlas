# kennss/SiliconScope

⭐ 1,058 · Swift · MIT · 推送 2026-12-15 · [GitHub](https://github.com/kennss/SiliconScope) · [官网](https://siliconscope.calidalab.ai/) · 个人维护

**Apple Silicon 无 sudo 系统监视器：显示 ANE/媒体引擎/内存带宽**

macOS 上的原生 SwiftUI 系统监视器，提供仪表盘与菜单栏套件，无需 sudo 读取 Apple Silicon 专属指标：ANE（神经引擎）活跃度、Media Engine 带宽、按引擎拆分的内存带宽、E/P 核频率与每进程功耗。3.0 起支持录制/回放指标与进程检查器；4.0 起通过在远程机器安装 agent，将远程 Mac、Linux GPU 主机或云服务器纳入同一仪表盘，连接经 TLS 加密与证书固定。要求 macOS 14+ 且为 Apple Silicon 芯片，预发布版 macOS 不受支持。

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

- 无需 sudo 读取 ANE 活跃度、Media Engine 与内存带宽指标
- 菜单栏可固定任意指标卡片，支持多种显示样式
- Record & Replay 将全部指标录成 .ssrec 文件并可回放
- Fleet 功能经 TLS 与令牌认证接入远程 Mac/Linux/云主机

## 适用场景

- 查看本地 LLM 推理时哪个硬件成为瓶颈
- 在菜单栏常驻查看 CPU/GPU/传感器读数
- 录制指标并回放以排查已错过的性能尖峰
- 从一台 Mac 监控局域网内多台机器的运行状态

## 场景标签

 · 领域:系统工具/性能监控

## 证据(README 行号)

> L15: A **sudoless Apple Silicon system monitor** — a native SwiftUI dashboard **and** a full
> L206: - **AI Workload view** — a bottleneck classifier (*bandwidth-bound* / *compute-bound* /
> L208:  ceiling — answers "what's limiting my local LLM right now?"

## 星数曲线

```mermaid
xychart-beta
    title "kennss/SiliconScope 星数(近 17 点)"
    x-axis ["2026-11-21", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-05", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-15", "2026-12-16", "2026-12-19", "2026-12-20"]
    y-axis "stars" 1023 --> 1062
    line [1026, 1031, 1035, 1042, 1043, 1044, 1043, 1046, 1051, 1053, 1052, 1054, 1055, 1056, 1059, 1058, 1058]
```

2026-11-21 1,026 → 2026-12-20 1,058（+32）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 high · 依据 README sha `84b38a681601` · [字段定义](../../DATASET.md)*
