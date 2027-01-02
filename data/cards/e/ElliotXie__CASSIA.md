# ElliotXie/CASSIA

⭐ 113 · Python · MIT · 推送 2026-12-28 · [GitHub](https://github.com/ElliotXie/CASSIA) · [官网](https://elliotxie.github.io/CASSIA/) · 组织维护

**给生信研究者的单细胞 RNA 数据细胞类型注释工具**

基于多 Agent LLM 的单细胞细胞类型注释框架，提供 Python 包、CLI 与 R 包三种使用方式，并附在线 Web UI。工作流为读取 Seurat/Scanpy 的 marker 基因表，调用 LLM 对各 cluster 生成可解释的细胞类型注释，支持批量注释、亚群细分、质量评分与 AnnotationBoost 精炼 agent，输出 HTML 报告。模型接入通过 API key 配置，兼容 OpenAI 格式端点与本地模型；注释结果依赖所配置模型的能力。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 读取 Seurat/Scanpy marker 表并批量注释多个 cluster
- 自动质量评分与 AnnotationBoost agent 精炼难定 cluster
- 支持任意 OpenAI 兼容端点及 Ollama/LM Studio 本地模型
- 提供 Python、CLI 与 R 包及在线 Web UI 四种入口

## 适用场景

- 对单细胞 RNA-seq 数据的各 cluster 自动标注细胞类型
- 对不同 LLM 在注释任务上的准确率与成本做基准评测
- 在本地运行开源模型以保护数据隐私

## 场景标签

`多智能体` `科研工具` `模型评测` · 领域:Agent 开发

## 证据(README 行号)

> L3: **CASSIA** (Collaborative Agent System for Single-cell Interpretable Annotation) is a tool that enhances cell type a
> L166: You can choose any model for annotation and scoring. CASSIA also supports custom providers (e.g., DeepSeek) and lo
> L157: runCASSIA_batch(

## 星数曲线

```mermaid
xychart-beta
    title "ElliotXie/CASSIA 星数(近 6 点)"
    x-axis ["2026-12-04", "2026-12-12", "2026-12-19", "2026-12-23", "2027-01-01", "2027-01-02"]
    y-axis "stars" 110 --> 115
    line [111, 112, 113, 114, 113, 113]
```

2026-12-04 111 → 2027-01-02 113（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-30 · 置信度 high · 依据 README sha `f6c2a58142f7` · [字段定义](../../DATASET.md)*
