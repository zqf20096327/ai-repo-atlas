# idlab-discover/RustiFlow

⭐ 29 · Rust · MIT · 推送 2026-12-17 · [GitHub](https://github.com/idlab-discover/RustiFlow) · [官网](https://idlab-discover.github.io/RustiFlow) · 组织维护

**为入侵检测研究生成网络流特征的开源工具**

用 Rust 与 eBPF（Aya 框架）构建的工具：从 pcap/pcapng 文件离线重建双向流，或在 Linux 上通过 tc 分类器实时捕获流量，输出逐流特征。提供 7 组特征集（basic/cic/cidds/nfstream/unsw-nb15/rustiflow/custom），rustiflow 集含 203 列（重传、TCP 质量信号等），并支持去除 IP/端口等污染特征。输出 Parquet/CSV/控制台，带 TOML 配置、TUI、早导出与事件环大小计算脚本。发布为 x86_64 Linux 预编译包，实时捕获需 root 或特定 capabilities。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 离线 pcap 与实时 eBPF 两种输入共用同一流表，语义一致
- 7 组特征集，rustiflow 集含 203 列，支持自定义特征集
- --drop-contaminant-features 去除 IP/端口等可被模型走捷径的原始标识
- 支持 Parquet/CSV 输出、确定性排序导出与交互式 TUI

## 适用场景

- 为入侵检测模型训练生成流级特征数据集
- 在 Linux 网关或镜像口实时提取流量特征
- 复现 CICFlowMeter/CIDDS/UNSW-NB15 风格的特征列
- 对长连接按时间间隔导出累积快照

## 场景标签

`网络安全` `模型训练` · 领域:学习与行业

## 证据(README 行号)

> L5: RustiFlow reconstructs bidirectional network flows and extracts per-flow
> L6: features for intrusion detection research and dataset generation. It reads
> L161: Realtime capture is Linux-only and needs root or `CAP_BPF`, `CAP_NET_ADMIN` and

## 星数曲线

```mermaid
xychart-beta
    title "idlab-discover/RustiFlow 星数(近 3 点)"
    x-axis ["2026-11-21", "2026-12-02", "2026-12-20"]
    y-axis "stars" 27 --> 30
    line [28, 29, 29]
```

2026-11-21 28 → 2026-12-20 29（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `8d703e70fdb3` · [字段定义](../../DATASET.md)*
