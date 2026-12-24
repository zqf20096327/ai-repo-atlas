# idlab-discover/RustiFlow

⭐ 29 · Rust · MIT · 推送 2026-12-24 · [GitHub](https://github.com/idlab-discover/RustiFlow) · [官网](https://idlab-discover.github.io/RustiFlow) · 个人维护

**用 Rust 与 eBPF 提取网络流特征、生成入侵检测数据集的工具**

RustiFlow 将 pcap/pcapng 离线文件或 Linux 实时抓包重建为双向流，并按多种特征集（basic/cic/cidds/nfstream/unsw-nb15/rustiflow/custom）导出 Parquet 或 CSV，面向入侵检测研究与数据集生成。离线与实时共用同一流表以保证语义一致；实时路径经 tc 挂载 Aya 构建的 eBPF 分类器，需 root 及 CAP_BPF 等能力；支持 --drop-contaminant-features 去除原始标识符，实验性功能含 GPU fold 与多种流布局。构建用 cargo build --release。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-knowledge` | 知识聚合/清单类 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 7 种特征集，最多 203 列，含 CICFlowMeter/CIDDS/NFStream/UNSW-NB15 风格
- 离线 pcap/pcapng 与 Linux 实时 eBPF 抓包共用同一流表
- 输出 Snappy 压缩 Parquet（内嵌特征名与类型）或 CSV，离线排序导出跨运行确定
- 可去除 IP/端口等原始标识符以防模型学习捷径

## 适用场景

- 为入侵检测模型训练生成带特征列的流级数据集
- 在 Linux 网关或镜像口实时采集并导出流特征
- 复现 CICFlowMeter/NFStream/UNSW-NB15 风格的特征计算

## 场景标签

`网络安全` · 领域:学习与行业

## 证据(README 行号)

> L5: RustiFlow reconstructs bidirectional network flows and extracts per-flow
> L6: features for intrusion detection research and dataset generation. It reads
> L46: |`rustiflow`|203|Everything, including TCP quality signals (duplicate ACKs, zero windows, close style), retransmiss

## 星数曲线

```mermaid
xychart-beta
    title "idlab-discover/RustiFlow 星数(近 3 点)"
    x-axis ["2026-11-25", "2026-12-02", "2026-12-24"]
    y-axis "stars" 27 --> 30
    line [28, 29, 29]
```

2026-11-25 28 → 2026-12-24 29（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-22 · 置信度 mid · 依据 README sha `69764fc0b045` · [字段定义](../../DATASET.md)*
