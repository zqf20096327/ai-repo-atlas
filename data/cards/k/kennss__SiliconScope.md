# kennss/SiliconScope

⭐ 1,046 · Swift · MIT · 推送 2026-11-30 · [GitHub](https://github.com/kennss/SiliconScope) · [官网](https://siliconscope.calidalab.ai/) · 个人维护

**Apple Silicon 免 sudo 系统监视器，含 ANE/带宽追踪**

基于 SwiftUI 的原生 macOS 系统监视器，免 sudo 读取 Apple Silicon 专属指标：ANE 神经引擎、Media Engine、内存带宽、E/P 核温度与频率、每进程功耗与神经引擎内存。提供仪表盘与菜单栏组件两种形态，支持录制回放指标、本地模型 tok/s 基准测量，以及通过代理把远程 Mac、Linux GPU 机器、云服务器接入同一面板。提供 Homebrew/DMG 安装，要求 macOS 14+ 且 Apple Silicon 芯片。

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

- 免 sudo 读取 ANE、Media Engine、内存带宽等 Apple Silicon 专属指标
- 每进程显示神经引擎内存占用（Process Inspector）
- 指标录制为 .ssrec 文件并可回放（Record & Replay）
- Fleet 功能通过代理聚合远程 Mac/Linux GPU 机器/云服务器

## 适用场景

- 查看本地 LLM 推理时的带宽/算力/散热瓶颈分类
- 定位哪个进程占用了神经引擎及其内存
- 在菜单栏常驻查看 CPU/GPU/传感器/电池指标
- 从一台 Mac 同时监控局域网内多台机器

## 场景标签

 · 领域:系统工具/硬件监控

## 证据(README 行号)

> L13: A **sudoless Apple Silicon system monitor** — a native SwiftUI dashboard **and** a full
> L204: - **AI Workload view** — a bottleneck classifier (*bandwidth-bound* / *compute-bound* /
> L211: - **Memory bandwidth** — CPU / GPU / Media / ANE / total GB/s (the local-LLM bottleneck signal)

## 星数曲线

```mermaid
xychart-beta
    title "kennss/SiliconScope 星数(近 18 点)"
    x-axis ["2026-10-31", "2026-11-01", "2026-11-02", "2026-11-06", "2026-11-08", "2026-11-10", "2026-11-11", "2026-11-12", "2026-11-14", "2026-11-21", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03"]
    y-axis "stars" 999 --> 1050
    line [1009, 1011, 1012, 1003, 1018, 1021, 1022, 1023, 1024, 1026, 1031, 1035, 1042, 1043, 1044, 1043, 1046, 1046]
```

2026-10-31 1,009 → 2026-12-03 1,046（+37）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-02 · 置信度 high · 依据 README sha `62159fdf2b4b` · [字段定义](../../DATASET.md)*
