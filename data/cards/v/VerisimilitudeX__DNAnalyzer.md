# VerisimilitudeX/DNAnalyzer

⭐ 186 · Java · MIT · 推送 2026-11-30 · [GitHub](https://github.com/VerisimilitudeX/DNAnalyzer) · 个人维护

**本地运行的基因组分析平台，分析 DNA 序列且数据不出设备**

以 Java（Gradle 构建）实现的基因组分析工具，提供 CLI 与 Spring Boot REST API 两种形态，Docker 可一键启动 Web UI 与 API。功能覆盖密码子/蛋白编码区识别、GC 富集区与启动子元件检测、多格式 FASTA/FASTQ 解析、基于 23andMe/AncestryDNA 导出数据的祖源估计与多基因风险评分，Smith-Waterman 比对可用 PyOpenCL GPU 加速。配置 OpenAI key 后可附加生成研究人员与普通读者两种报告，--no-ai 可跳过。性状预测声明仅供教育用途，不可用于医疗决策。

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

- 全部分析在本地设备完成，遗传数据不上传
- CLI 与 REST API 双形态，6 种分析 profile（basic/detailed/quick/research/mutation/clinical）
- 23andMe/AncestryDNA 基因型文件对齐 PRS 权重表，标记缺失变异
- Smith-Waterman 比对支持 PyOpenCL GPU 加速，含纯 Python CPU 回退

## 适用场景

- 离线分析 FASTA/FASTQ 序列的蛋白编码区与启动子元件
- 用 23andMe 导出数据在本地计算多基因风险评分
- 通过 REST API 把序列分析接入批量脚本或自建服务

## 场景标签

`数据分析` `科研工具` · 领域:效率与自动化

## 证据(README 行号)

> L19: DNAnalyzer is an AI-powered, privacy-first platform for genomic analysis. All computation happens locally on your d
> L40: |Codon and protein detection|Identifies protein-coding regions, amino-acid chains, and genomic indicators|
> L46: |Ancestry estimation|Continental ancestry from 23andMe or AncestryDNA exports, on device|

## 星数曲线

```mermaid
xychart-beta
    title "VerisimilitudeX/DNAnalyzer 星数(近 4 点)"
    x-axis ["2026-11-06", "2026-11-16", "2026-11-29", "2026-12-06"]
    y-axis "stars" 184 --> 188
    line [185, 187, 186, 186]
```

2026-11-06 185 → 2026-12-06 186（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-06 · 置信度 high · 依据 README sha `e4381d0d9074` · [字段定义](../../DATASET.md)*
