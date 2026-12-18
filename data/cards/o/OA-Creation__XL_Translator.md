# OA-Creation/XL_Translator

⭐ 56 · Python · MIT · 推送 2026-12-17 · [GitHub](https://github.com/OA-Creation/XL_Translator) · [官网](https://github.com/OA-Creation/XL_Translator/releases/latest) · 组织维护 · 中文 README

**开源桌面文档翻译软件：保格式翻 Excel/Word/PPT/PDF/CAD/字幕**

基于 Tauri 2 与 Python 文档处理引擎的桌面应用，将 Excel、Word、PPT、PDF、CAD 图纸（DWG/DXF）、字幕与文本翻译后写回原文件格式，支持双语对照或仅译文。翻译流程含通读全文定术语、逐条规则检查与修复、全文审校和记忆库。模型服务在设置中配置 API 密钥即可使用，云端与本地模型均可；文件在本机读取写入，本地模型时文档不出本机。提供扩展机制（adapter.json + adapter.py）接入新格式，并可作为 MCP 服务器供智能体调用。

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

- 译文写回原格式，保留公式、编号、表格、版式，可选双语对照
- 支持 OpenAI、Claude、DeepSeek、Ollama 等云端与本地模型，使用本地模型时文档不离开本机
- 自定义翻译规则、术语与记忆库，规则可导出为 .xltrules 分享
- Python 扩展机制接入新格式，并可作为 MCP 服务器供 Claude Code、Cursor 等调用

## 适用场景

- 翻译学术论文并保留公式与双栏排版
- 翻译 CAD 建筑图纸中的门窗表与标注
- 本地模型环境下离线翻译涉密文档
- 让智能体通过 MCP 调用命令行批量翻译

## 场景标签

`AI 写作` · 领域:内容生成

## 证据(README 行号)

> L5: **开源免费的文档翻译软件：Excel、Word、PPT、PDF、CAD 图纸、字幕、文本都能翻，译文直接写回原文件。你要的格式不在其中？写个扩展就能加。**
> L18: - **文件格式不变**：译文写回原文件，格式、版式、公式、编号尽量原样保留；可选双语对照或仅译文。
> L96: |云端|OpenAI、Claude、DeepSeek、智谱 GLM、阿里百炼、硅基流动，以及其他 OpenAI 兼容接口|

## 星数曲线

```mermaid
xychart-beta
    title "OA-Creation/XL_Translator 星数(近 9 点)"
    x-axis ["2026-12-07", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18"]
    y-axis "stars" 40 --> 57
    line [41, 43, 46, 47, 48, 49, 51, 53, 56]
```

2026-12-07 41 → 2026-12-18 56（+15）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-07 · 置信度 high · 依据 README sha `71af8ea40fe5` · [字段定义](../../DATASET.md)*
