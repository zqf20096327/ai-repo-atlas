# ChaoKapoor750/giskard-ai

⭐ 671 · Rust · NOASSERTION · 推送 2026-12-31 · [GitHub](https://github.com/ChaoKapoor750/giskard-ai) · [官网](https://chaokapoor750.github.io/giskard-ai/) · 个人维护

**Giskard AI 的 Windows 参考页：ML 模型偏见与安全测试平台介绍**

这是一个独立撰写的 Giskard AI 参考页面（Windows 10/11 语境），以风险分析师访谈形式呈现平台工作流：加载模型与数据集、标注敏感特征、运行偏见扫描与切片分析、what-if 单特征扰动测试、漏洞扫描，并导出 PDF 报告与 SARIF 供治理与安全团队使用。声明为独立内容，与 Giskard 公司无隶属关系。页面本身不含安装命令或源码，主题标签含安装/教程类关键词但正文未提供相应步骤。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | NOASSERTION |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 覆盖偏见扫描、切片探索、what-if 测试与漏洞扫描的工作流描述
- 支持导出 PDF 报告与 SARIF 格式供安全团队读取
- 以保险业风险分析师视角描述模型上线前审计流程

## 适用场景

- 模型上线前按敏感属性做偏见扫描与子群分析
- 将扫描结果导出 SARIF/PDF 交安全与治理团队归档
- 为待审模型建立敏感特征与切片定义的配置文件

## 场景标签

`模型评测` · 领域:评测与运维

## 证据(README 行号)

> L1: Giskard AI - ML Model Bias and Security Testing for Windows 10/11
> L26: Most mornings start with the scan dashboard. I load the model build the data team pushed overnight, run the bias sc
> L60: Giskard AI is a product of Giskard. Windows 10 and 11 are trademarks of Microsoft Corporation. This page is an inde

## 星数曲线

```mermaid
xychart-beta
    title "ChaoKapoor750/giskard-ai 星数(近 9 点)"
    x-axis ["2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-30", "2026-12-31", "2027-01-01", "2027-01-02"]
    y-axis "stars" 0 --> 638
    line [44, 182, 256, 373, 438, 503, 573, 584, 584]
```

2026-12-24 44 → 2027-01-02 584（+540）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-24 · 置信度 mid · 依据 README sha `f8066474000a` · [字段定义](../../DATASET.md)*
