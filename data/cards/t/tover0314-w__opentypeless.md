# tover0314-w/opentypeless

⭐ 717 · Rust · MIT · 推送 2026-12-01 · [GitHub](https://github.com/tover0314-w/opentypeless) · [官网](https://www.opentypeless.com) · 个人维护 · 中文 README

**开源跨平台 AI 语音输入应用：按热键说话即得润色文本**

基于 Tauri 的桌面应用，覆盖 macOS/Windows/Linux。按热键说话后经语音识别与 LLM 润色，在当前应用中输出文本；另提供选中文本改写、翻译与一问一答式 Ask Anything。语音识别与改写模型可分开配置，支持托管云、自带 API key 或本地/自托管兼容端点。本地保存词典、纠正规则、应用感知映射与历史记录；界面支持 10 种语言，20+ 翻译目标语言。发布安装包见 Releases，开发构建标注为非稳定版。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 应用感知写作：本地检测活动应用并适配文体
- 语音识别与 LLM 润色可分别配置（云/BYOK/本地端点）
- 本地词典、纠正规则、导入导出与可搜索历史
- 听写/改写/翻译/Ask Anything 多热键工作流

## 适用场景

- 在任何应用中按热键语音输入并自动润色
- 对选中文字口述改写、摘要或翻译指令
- 用自带 API key 或本地模型端点运行语音输入
- 自定义术语词典纠正专有名词的转写错误

## 场景标签

`语音识别` `AI 写作` · 领域:内容生成

## 证据(README 行号)

> L9:  Open-source alternative to Wispr Flow and Superwhisper for AI voice input, rewriting, and voice Q&A on macOS, Windo
> L66: |Dictation and cleanup|Turn speech into text, optionally organize it with your chosen model, then copy or use suppo
> L105: Configure speech recognition and AI rewriting separately. Use managed Cloud, your own provider keys, or compatible

## 星数曲线

```mermaid
xychart-beta
    title "tover0314-w/opentypeless 星数(近 22 点)"
    x-axis ["2026-10-31", "2026-11-01", "2026-11-02", "2026-11-06", "2026-11-08", "2026-11-10", "2026-11-11", "2026-11-12", "2026-11-13", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03"]
    y-axis "stars" 628 --> 725
    line [647, 648, 651, 636, 671, 673, 676, 679, 684, 685, 687, 691, 692, 695, 696, 699, 703, 705, 710, 711, 713, 717]
```

2026-10-31 647 → 2026-12-03 717（+70）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-30 · 置信度 mid · 依据 README sha `c9d7211e2987` · [字段定义](../../DATASET.md)*
