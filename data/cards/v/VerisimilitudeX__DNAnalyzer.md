# VerisimilitudeX/DNAnalyzer

⭐ 187 · Java · MIT · 推送 2026-12-31 · [GitHub](https://github.com/VerisimilitudeX/DNAnalyzer) · 组织维护

**面向基因组研究者的本地隐私 DNA 分析工具：序列与基因型分析不出本机**

以 Java CLI 与 Spring Boot REST API 形式提供的基因组分析平台：检测蛋白质编码区、GC 富集区与启动子元件，解析 FASTA/FASTQ 输入，对 23andMe/AncestryDNA 基因型文件做多基因风险评分并标记缺失变异，Smith-Waterman 比对可经 PyOpenCL GPU 加速并带 CPU 回退。所有计算在本地设备执行，遗传数据不离开机器；可选配置 OpenAI key 生成研究者与普通读者双版本报告，可用 --no-ai 跳过。提供 Docker 与 Gradle 构建两条安装路径，性状预测声明仅供教育用途。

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

- 蛋白质编码区、GC 富集区、BRE/TATA/INR/DPE 启动子元件检测
- 23andMe/AncestryDNA 基因型文件的多基因风险评分，逐 SNP 贡献与缺失标记
- Smith-Waterman 比对可选 PyOpenCL GPU 加速，纯 Python CPU 回退
- 可选 AI 报告：研究者版与普通读者版，--no-ai 可跳过模型调用

## 适用场景

- 离线分析 FASTA/FASTQ 序列，生成 QC 图表与 HTML 报告
- 对消费级基因检测导出数据计算疾病风险评分
- 通过 REST API 把序列分析集成到自动化流程
- 打包分析会话为 ZIP 用于归档与分享

## 场景标签

`科研工具` · 领域:学习与行业

## 证据(README 行号)

> L19: DNAnalyzer is an AI-powered, privacy-first platform for genomic analysis. All computation happens locally on your d
> L43: |Neurological genomic markers|Screens for variants linked to autism, ADHD, and schizophrenia|
> L124: ### Optional: AI-generated reports

## 星数曲线

```mermaid
xychart-beta
    title "VerisimilitudeX/DNAnalyzer 星数(近 3 点)"
    x-axis ["2026-12-03", "2026-12-09", "2027-01-01"]
    y-axis "stars" 185 --> 188
    line [186, 187, 187]
```

2026-12-03 186 → 2027-01-01 187（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-30 · 置信度 high · 依据 README sha `1c418070942c` · [字段定义](../../DATASET.md)*
