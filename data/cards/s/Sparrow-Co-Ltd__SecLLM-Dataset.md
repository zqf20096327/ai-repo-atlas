# Sparrow-Co-Ltd/SecLLM-Dataset

⭐ 74 · Python · CC-BY-4.0 · 推送 2026-11-23 · [GitHub](https://github.com/Sparrow-Co-Ltd/SecLLM-Dataset) · [官网](https://sparrow-co-ltd.github.io/SecLLM-Dataset-Portal/) · 组织维护 · 中文 README

**面向 LLM 训练的安全漏洞检测/修复静态分析数据集**

由 SAST 工具（Sparrow）在真实开源代码上产生的漏洞发现构建的 JSON Lines 数据集，覆盖 Java、C/C++、Python、JavaScript/TypeScript、Go 七种语言。每条记录含完整源文件、漏洞行、韩/英双语漏洞类型描述、同类型危险/安全示例、污点流轨迹（source→branch→sink）及经复测确认的修复补丁；核心数据仅保留经至少两名 LLM 审查员标注为真阳性的发现，另设社区贡献数据层。仓库附带 schema 校验脚本与模型 SFT 训练代码。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-knowledge` | 知识聚合/清单类 |
| 许可风险 | `viral` | CC-BY-4.0 |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 每条记录含完整源文件、污点流轨迹与经 SAST 复测确认的补丁
- 韩/英双语漏洞类型描述与危险/安全示例
- 核心数据仅保留经两名独立 LLM 审查员确认的真阳性发现
- 附带 schema 校验脚本与模型 SFT 训练代码

## 适用场景

- 训练或评测模型做漏洞检测、解释生成与补丁生成
- 构建基于污点流的推理路径学习数据
- 按语言切分的测试集上对比不同模型修复能力

## 场景标签

`模型评测` `网络安全` · 领域:评测与运维

## 证据(README 行号)

> L10: > **A static-analysis-based dataset for training LLMs to detect, explain, and patch security vulnerabilities**
> L13: found in real open-source code, packaged as JSON Lines for LLM training and evaluation.
> L54: Files are **JSON Lines**: one line is one vulnerability instance (a JSON object).

## 星数曲线

```mermaid
xychart-beta
    title "Sparrow-Co-Ltd/SecLLM-Dataset 星数(近 11 点)"
    x-axis ["2026-10-27", "2026-10-28", "2026-10-30", "2026-11-06", "2026-11-08", "2026-11-10", "2026-11-11", "2026-11-12", "2026-11-25", "2026-11-26", "2026-11-29"]
    y-axis "stars" 26 --> 78
    line [31, 33, 34, 30, 34, 38, 49, 52, 73, 74, 74]
```

2026-10-27 31 → 2026-11-29 74（+43）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-29 · 置信度 high · 依据 README sha `936d7d82d212` · [字段定义](../../DATASET.md)*
