# VerisimilitudeX/DNAnalyzer

⭐ 187 · Java · MIT · 推送 2026-12-07 · [GitHub](https://github.com/VerisimilitudeX/DNAnalyzer) · 个人维护

**本地隐私优先的 DNA/基因组分析平台，含 CLI 与 REST API**

以 Java 实现的基因组分析工具：识别蛋白质编码区、GC 富集区与启动子元件，解析 FASTA/FASTQ 输入，支持从 23andMe/AncestryDNA 导出文件做多基因风险评分与祖源估计，Smith-Waterman 比对可选用 PyOpenCL GPU 加速。所有计算在本地设备完成，不上传数据。提供 CLI 脚本、Spring Boot REST API、Docker Compose 部署；配置 OpenAI key 后可生成研究者/普通读者两类报告，可用 --no-ai 跳过。性状预测仅声明用于教育用途，不得用于医疗决策。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- FASTA/FASTQ/纯文本多格式解析与蛋白质、启动子元件检测
- 解析 23andMe/AncestryDNA 基因型文件并对齐 PRS 权重表，标记缺失变异
- 全部计算本地运行，无中心化存储
- CLI、REST API、Web UI 与 Docker Compose 多种使用方式

## 适用场景

- 在本地脚本化批量分析 FASTA 序列文件
- 用自己的 23andMe 导出数据计算多基因风险评分
- 通过 REST API 将序列分析集成到其他流程中

## 场景标签

 · 领域:生物信息学/基因组学

## 证据(README 行号)

> L19: DNAnalyzer is an AI-powered, privacy-first platform for genomic analysis. All computation happens locally on your d
> L40: |Codon and protein detection|Identifies protein-coding regions, amino-acid chains, and genomic indicators|
> L46: |Ancestry estimation|Continental ancestry from 23andMe or AncestryDNA exports, on device|

## 星数曲线

```mermaid
xychart-beta
    title "VerisimilitudeX/DNAnalyzer 星数(近 5 点)"
    x-axis ["2026-11-12", "2026-11-16", "2026-11-29", "2026-12-09", "2026-12-11"]
    y-axis "stars" 184 --> 188
    line [185, 187, 186, 187, 187]
```

2026-11-12 185 → 2026-12-11 187（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-09 · 置信度 high · 依据 README sha `76a93f2b580c` · [字段定义](../../DATASET.md)*
