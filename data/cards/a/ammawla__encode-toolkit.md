# ammawla/encode-toolkit

⭐ 21 · Python · AGPL-3.0 · 推送 2026-12-23 · [GitHub](https://github.com/ammawla/encode-toolkit) · [官网](https://pypi.org/project/encode-toolkit/) · 个人维护

**给生物医学研究者的 ENCODE 基因组数据 MCP 服务器与 Claude 插件**

面向 ENCODE 项目功能基因组数据的 MCP 服务器与 Claude Code 插件：为 Claude 提供 20 个工具（实验/文件检索、批量下载、实验追踪与 MD5 校验），47 个编码 ENCODE 数据标准与 QC 阈值的技能，以及 7 个带固定 Docker 镜像与 conda 环境的 Nextflow 流水线；另交叉引用 GTEx、ClinVar、gnomAD 等 13 个数据库。公开数据无需 ENCODE 账号，仅连接 ENCODE 自身服务器、不发送遥测；未公开数据需可选配置凭据。独立项目，非 ENCODE 官方出品。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `viral` | AGPL-3.0 |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 20 个 MCP 工具覆盖 ENCODE 检索、下载（含 MD5 校验）与实验追踪
- 47 个技能编码 ENCODE 数据标准与 QC 阈值
- 7 个可复现 Nextflow 流水线（固定 Docker 镜像与 conda 环境）
- 交叉引用 13 个数据库（GTEx/ClinVar/gnomAD/GWAS Catalog 等）

## 适用场景

- 用自然语言检索并批量下载特定组织/实验的 ChIP-seq、ATAC-seq 数据
- 将增强子峰与 GWAS 变异、ClinVar 致病性、GTEx 表达做交叉分析
- 对自己的 FASTQ 运行 ENCODE 标准 QC 阈值的分析流水线
- 生成带完整溯源链的论文方法部分与引用

## 场景标签

`科研工具` · 领域:学习与行业

## 证据(README 行号)

> L28: **ENCODE Toolkit** is an open-source MCP (Model Context Protocol) server and Claude Code plugin for the ENCODE Proj
> L32: Ask in plain English, in one conversation: find H3K27ac peaks in pancreas, overlap them with GWAS variants, check C

## 星数曲线

```mermaid
xychart-beta
    title "ammawla/encode-toolkit 星数(近 3 点)"
    x-axis ["2026-11-26", "2026-12-12", "2026-12-25"]
    y-axis "stars" 19 --> 22
    line [20, 21, 21]
```

2026-11-26 20 → 2026-12-25 21（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-25 · 置信度 low · 依据 README sha `e6970c9db275` · [字段定义](../../DATASET.md)*
