# NVIDIA-NeMo/Anonymizer

⭐ 153 · Python · Apache-2.0 · 推送 2026-12-23 · [GitHub](https://github.com/NVIDIA-NeMo/Anonymizer) · [官网](https://nvidia-nemo.github.io/Anonymizer/latest/) · 组织维护

**面向开发者的 PII 检测与匿名化文本处理库**

NVIDIA NeMo 框架下的文本匿名化工具：通过 GLiNER-PII 加 LLM 增强校验检测文本中的敏感实体，提供 substitute、redact、annotate、hash 四种替换策略，另有 rewrite 模式。提供 CLI 与 Python API，可在完整运行前用 preview 预览结果，支持自定义模型端点的 providers YAML 配置，仓库附带 Agent Skill 与本地模型部署工具。以英文数据测试为主，多语言质量未系统评估。匿名运行级遥测可关闭。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- GLiNER-PII 与 LLM 增强校验的实体检测
- substitute/redact/annotate/hash 四种替换策略
- CLI 与 Python API 双入口，preview 预览与 trace 诊断
- providers YAML 支持自定义模型端点

## 适用场景

- 发布数据集或日志前脱敏文本中的个人身份信息
- 为合成数据生成管线准备匿名化文本
- 在服务中对内存中的文本记录做匿名化处理

## 场景标签

`文档解析` · 领域:知识与检索

## 证据(README 行号)

> L6: **Detect and replace sensitive entities in text using LLM-powered workflows.**
> L10: - **Detect entities** using GLiNER-PII and LLM-based augmentation and validation
> L194: - Python 3.11+

## 星数曲线

```mermaid
xychart-beta
    title "NVIDIA-NeMo/Anonymizer 星数(近 12 点)"
    x-axis ["2026-11-26", "2026-11-29", "2026-12-03", "2026-12-04", "2026-12-06", "2026-12-10", "2026-12-15", "2026-12-16", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25"]
    y-axis "stars" 138 --> 154
    line [139, 140, 141, 142, 143, 144, 145, 149, 150, 152, 153, 153]
```

2026-11-26 139 → 2026-12-25 153（+14）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 high · 依据 README sha `ed6dd1475d44` · [字段定义](../../DATASET.md)*
