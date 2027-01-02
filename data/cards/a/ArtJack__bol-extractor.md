# ArtJack/bol-extractor

⭐ 46 · Python · MIT · 推送 2026-09-05 · [GitHub](https://github.com/ArtJack/bol-extractor) · [官网](https://artjeck.com) · 个人维护

**从提单 PDF 提取结构化货运数据的 Python 工具**

面向货运领域的 Python 工具，调用 Anthropic Claude 的文档理解 API 读取提单 PDF，输出规范化的货运记录（提单号、起送货日期、发货人/收货人、货物、重量、承运商等）。支持单文件与批量文件夹处理，结果保存为 JSON 并汇总导出 Excel。隐私设计：仓库只含代码，源 PDF 与输出均被 git 忽略，需自备 Anthropic API key。项目处于早期阶段，提取 prompt 与 schema 仍在演进。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 读取提单 PDF 并经 Claude 生成规范化货运记录
- 支持批量处理文件夹内 PDF 并导出 Excel 汇总
- 隐私设计：源 PDF、JSON 输出与密钥均不入库

## 适用场景

- 将提单 PDF 批量转成结构化 JSON 数据
- 生成货运汇总电子表格供内部使用

## 场景标签

`文档解析` · 领域:知识与检索

## 证据(README 行号)

> L5: The project currently uses Anthropic Claude's document understanding API to read BOL PDFs and return a normalized sh
> L25: - Reads a single BOL PDF and sends it to Claude for structured extraction

## 星数曲线

```mermaid
xychart-beta
    title "ArtJack/bol-extractor 星数(近 4 点)"
    x-axis ["2026-12-13", "2026-12-14", "2027-01-01", "2027-01-02"]
    y-axis "stars" 43 --> 83
    line [79, 80, 46, 46]
```

2026-12-13 79 → 2027-01-02 46（-33）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-12 · 置信度 high · 依据 README sha `4279c59fa9e4` · [字段定义](../../DATASET.md)*
