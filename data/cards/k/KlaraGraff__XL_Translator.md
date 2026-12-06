# KlaraGraff/XL_Translator

⭐ 41 · Python · MIT · 推送 2026-12-05 · [GitHub](https://github.com/KlaraGraff/XL_Translator) · [官网](https://github.com/KlaraGraff/XL_Translator/releases/latest) · 个人维护 · 中文 README

**用大模型翻译文档的桌面应用，译文写回原格式**

开源桌面应用，将 Excel、Word、PPT、PDF/图片、CAD 图纸（DWG/DXF）、字幕和文本用大模型翻译，译文写回原文件并保留格式、公式、编号，可选双语对照或仅译文。质量机制包括翻译前通读全文定术语、逐条规则检查与模型复查、全文审校和翻译记忆库；支持自定义翻译规则并可导出分享。文件在本机处理，使用本地模型时文档不离开本机；可扩展新格式，并可作为 MCP 服务器供智能体调用。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 支持 Excel/Word/PPT/PDF/CAD/字幕/文本翻译，译文写回原格式
- 支持云端模型（OpenAI、Claude、DeepSeek 等）与本地模型（Ollama、LM Studio）
- 自定义翻译规则、术语与记忆库，规则可导出为 .xltrules 分享
- 可作为 MCP 服务器供 Claude Code、Cursor 等智能体调用

## 适用场景

- 翻译保持原格式的学术论文和工程文档
- 翻译 CAD 图纸中的标注与表格
- 用本地模型离线翻译涉密文档
- 批量翻译文件夹中多种格式的文件

## 场景标签

 · 领域:文档翻译工具

## 证据(README 行号)

> L5: **开源免费的文档翻译软件：Excel、Word、PPT、PDF、CAD 图纸、字幕、文本都能翻，译文直接写回原文件。你要的格式不在其中？写个扩展就能加。**
> L20: - **模型自己选**：云端或本地模型都行（OpenAI、Claude、DeepSeek、Ollama 等），文件在本机处理。
> L96: |云端|OpenAI、Claude、DeepSeek、智谱 GLM、阿里百炼、硅基流动，以及其他 OpenAI 兼容接口|

## 星数曲线

```mermaid
xychart-beta
    title "KlaraGraff/XL_Translator 星数(近 14 点)"
    x-axis ["2026-11-01", "2026-11-02", "2026-11-08", "2026-11-10", "2026-11-12", "2026-11-14", "2026-11-16", "2026-11-18", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-12-05", "2026-12-06"]
    y-axis "stars" 13 --> 43
    line [15, 21, 28, 29, 30, 31, 32, 33, 35, 36, 37, 39, 40, 41]
```

2026-11-01 15 → 2026-12-06 41（+26）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-06 · 置信度 high · 依据 README sha `fd64a6a6d5d0` · [字段定义](../../DATASET.md)*
