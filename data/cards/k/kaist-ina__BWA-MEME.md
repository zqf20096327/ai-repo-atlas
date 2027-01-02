# kaist-ina/BWA-MEME

⭐ 142 · C++ · MIT · 推送 2026-12-17 · [GitHub](https://github.com/kaist-ina/BWA-MEME) · [官网](https://ina.kaist.ac.kr/projects/bwa-meme/) · 组织维护

**面向 NGS 测序用户的 CPU 端 DNA 短读比对加速工具**

用学习型索引（Learned-index/P-RMI）替换 BWA-MEM2 的 FM-index 播种模块的比对工具，生成与 BWA-MEM2 及 bwa mem 0.7.17 相同的 SAM 输出。面向在 CPU-only 机器上使用 BWA-MEM/BWA-MEM2 的用户，通过添加 -7 单个选项即可部署，播种吞吐量最高 3.32 倍、端到端比对吞吐量最高 1.4 倍，无需 GPU/FPGA 等专用硬件。限制：索引至少需 38GB 内存（完整加速建议 140-192GB RAM），高吞吐流水线中瓶颈可能转移到 samtools 排序，需配合 mbuffer 等做流水线调整。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | `cpu-ok` | |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 生成与 BWA-MEM2 及 bwa mem 0.7.17 相同的 SAM 输出
- 播种模块采用 Learned-index（P-RMI），无需专用硬件
- 提供 Bioconda 安装与源码编译两种方式，并提供预训练模型与索引下载
- 支持 38GB 至 128GB 内存规模的索引模式切换

## 适用场景

- 在 CPU-only 服务器上对人类参考基因组做全基因组测序比对
- 搭建低成本高吞吐的 NGS 比对集群
- 以替换选项方式接入现有 BWA-MEM2 流水线而不改变比对结果

## 场景标签

`科研工具` · 领域:学习与行业

## 证据(README 行号)

> L1: # BWA-MEME: BWA-MEM emulated with a machine learning approach
> L32: #### The seeding module of BWA-MEME uses Learned-index. This results in 3.32x higher seeding throughput compared to
> L150: > **Youngmok Jung, Dongsu Han, BWA-MEME: BWA-MEM emulated with a machine learning approach, Bioinformatics, Volume

## 星数曲线

```mermaid
xychart-beta
    title "kaist-ina/BWA-MEME 星数(近 5 点)"
    x-axis ["2026-12-03", "2026-12-04", "2026-12-26", "2026-12-27", "2027-01-02"]
    y-axis "stars" 138 --> 143
    line [139, 140, 141, 142, 142]
```

2026-12-03 139 → 2027-01-02 142（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-09 · 置信度 high · 依据 README sha `6614e77bf76b` · [字段定义](../../DATASET.md)*
