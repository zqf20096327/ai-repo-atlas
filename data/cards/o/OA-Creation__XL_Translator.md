# OA-Creation/XL_Translator

⭐ 64 · Python · MIT · 推送 2026-12-21 · [GitHub](https://github.com/OA-Creation/XL_Translator) · [官网](https://github.com/OA-Creation/XL_Translator/releases/latest) · 个人维护 · 中文 README

**给需要翻译文档的用户：Excel/Word/PDF/CAD 等格式 AI 翻译并写回原文件**

桌面端文档翻译软件，内置 Excel、Word、PPT、PDF、CAD 图纸（DWG/DXF）、字幕与文本格式，译文写回原文件，支持双语对照或仅译文。翻译通过用户配置的模型服务完成，分云端 API、国内订阅套餐预设、订阅账号 OAuth 登录（实验性）与本地模型四种接入方式。质量机制包括翻译前通读全文、逐条规则检查与复核标记、全文审校和翻译记忆库；自定义规则可导出分享，格式可通过 Python 扩展接入。macOS 12+/Windows 10+ 提供安装包。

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

- 译文写回原格式：保留单元格格式、公式、自动编号、CAD 标注位置
- 四种模型接入：OpenAI 兼容云端 API、国内订阅套餐预设、OAuth 订阅登录（实验性）、Ollama/LM Studio 本地模型
- 翻译记忆库与自定义规则（保留原文、保护片段、核对），规则可导出为 .xltrules
- 可作为 MCP 服务器供 Claude Code、Cursor 等智能体调用，并支持命令行翻译

## 适用场景

- 把中文施工图（DWG/DXF）翻成法文或英文，标注写回原位置
- 翻译工程量清单、报价单，合并单元格与数字格式保持不变
- 学术论文 PDF/Word 翻译，公式与双栏排版保留
- 用本地模型离线翻译，文件不出本机

## 场景标签

 · 领域:文档工具/翻译

## 证据(README 行号)

> L5: **开源免费的文档翻译软件：Excel、Word、PPT、PDF、CAD 图纸、字幕、文本都能翻，译文直接写回原文件。你要的格式不在其中？写个扩展就能加。**
> L20: - **模型自己选**：云端或本地模型都行（OpenAI、Claude、DeepSeek、Ollama 等），文件在本机处理。
> L109: |云端 API（推荐，OpenAI 兼容）|OpenAI、Claude、DeepSeek、硅基流动及其他 OpenAI 兼容接口|使用官方或兼容 API 密钥按量调用，默认首选；稳定、支持高并发与自动故障转移|

## 星数曲线

```mermaid
xychart-beta
    title "OA-Creation/XL_Translator 星数(近 13 点)"
    x-axis ["2026-12-07", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22"]
    y-axis "stars" 39 --> 66
    line [41, 43, 46, 47, 48, 49, 51, 53, 56, 58, 61, 63, 64]
```

2026-12-07 41 → 2026-12-22 64（+23）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `1bbadb2fd90f` · [字段定义](../../DATASET.md)*
