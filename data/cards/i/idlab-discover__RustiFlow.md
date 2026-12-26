# idlab-discover/RustiFlow

⭐ 29 · Rust · MIT · 推送 2026-12-24 · [GitHub](https://github.com/idlab-discover/RustiFlow) · [官网](https://idlab-discover.github.io/RustiFlow) · 组织维护

**网络流量特征提取工具：从 pcap 或实时接口生成 ML 数据集**

Rust 编写、使用 eBPF 的双向网络流特征提取工具，可离线读取 pcap/pcapng 或在 Linux 接口上实时抓包，输出 Parquet/CSV 流特征表。提供 6 组内置特征集（含 CICFlowMeter、CIDDS、NFStream、UNSW-NB15 风格）及自定义特征定义。安装途径包括发布版 bundle、Debian 包、systemd 服务、Docker 构建与源码编译；实时抓包需 root 或 CAP_BPF/CAP_NET_ADMIN/CAP_PERFMON 权限，VERBS 后端仅限隔离测试接口。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 6 组内置特征集（basic 10 列至 rustiflow 203 列）加自定义特征定义
- 离线 pcap/pcapng 与 Linux TC/eBPF 实时抓包两种模式，支持文件轮转与 io-uring 预取
- 输出 Snappy Parquet 与 CSV，支持 --status-json 自动化流水线与退出码校验
- 支持 RDMA/VERBS 后端与 mlx5 多队列接收

## 适用场景

- 为网络入侵检测模型批量生成流级特征数据集
- 在 Linux 网关上实时采集流量并持续导出特征文件
- 复现 CICFlowMeter 或 NFStream 风格的特征列

## 场景标签

 · 领域:网络安全/网络监测/ML 数据准备

## 证据(README 行号)

> L5: Extract bidirectional flow features from pcap, pcapng or live Linux
> L29: |`cic`|100|CICFlowMeter-style|
> L31: |`nfstream`|71|NFStream-inspired|

## 星数曲线

```mermaid
xychart-beta
    title "idlab-discover/RustiFlow 星数(近 3 点)"
    x-axis ["2026-11-27", "2026-12-02", "2026-12-26"]
    y-axis "stars" 27 --> 30
    line [28, 29, 29]
```

2026-11-27 28 → 2026-12-26 29（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-25 · 置信度 mid · 依据 README sha `3e5bdeb7b3a5` · [字段定义](../../DATASET.md)*
