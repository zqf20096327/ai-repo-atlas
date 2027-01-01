# mnardit/beetroot-releases

⭐ 361 · TypeScript · Apache-2.0 · 推送 2026-12-29 · [GitHub](https://github.com/mnardit/beetroot-releases) · [官网](https://max.nardit.com/beetroot) · 个人维护

**Windows 剪贴板管理器：可搜索历史、标签、OCR 与自选 AI 转换**

面向 Windows 10/11 的免费开源剪贴板管理器，用 Rust/Tauri 构建。核心功能：跨重启保存的可搜索历史（支持模糊匹配、正则、按来源应用过滤）、标签系统（预置 4 个可改名标签）、离线文本转换（排序/去重）、调用 Windows OCR 的截图取词，以及可选 AI 转换（翻译/摘要/自定义提示词）。AI 部分需用户自带 API key（OpenAI/Gemini/Anthropic/DeepSeek）或本地模型（Ollama/LM Studio），密钥存于 Windows Credential Manager。历史默认上限 500 条，数据库本地存储且不加密，无遥测。提供 9 主题、26 种界面语言。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 可搜索剪贴板历史：支持模糊匹配、正则、来源应用过滤，重启后保留
- 标签系统与星标保护，自动清理不删除带标签/星标的剪贴项
- 右键截图调用 Windows OCR 提取文本，安装语言包后可离线使用
- 可选 AI 转换：自带 key（OpenAI/Gemini/Anthropic/DeepSeek）或本地模型（Ollama/LM Studio）

## 适用场景

- 找回上周复制过的命令或文本片段并快速粘贴
- 多段文本合并粘贴与按标签整理剪贴内容
- 从截图提取文字而无需联网
- 用自选模型对剪贴文本做翻译或摘要

## 场景标签

`OCR` · 领域:感知与多模态

## 证据(README 行号)

> L17: I missed Paste when I moved from Mac to Windows, so I built Beetroot, a free, open-source clipboard manager for Win
> L63: For translations, summaries or your own prompts, set up a model in **Settings > AI**. Bring your own API key for Op

## 星数曲线

```mermaid
xychart-beta
    title "mnardit/beetroot-releases 星数(近 18 点)"
    x-axis ["2026-12-03", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-14", "2026-12-17", "2026-12-19", "2026-12-20", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-30", "2026-12-31", "2027-01-01"]
    y-axis "stars" 189 --> 376
    line [204, 205, 206, 207, 206, 207, 208, 211, 212, 264, 312, 334, 338, 343, 348, 356, 361, 361]
```

2026-12-03 204 → 2027-01-01 361（+157）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-30 · 置信度 high · 依据 README sha `fc6c9f1bda9d` · [字段定义](../../DATASET.md)*
