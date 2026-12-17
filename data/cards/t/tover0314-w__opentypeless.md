# tover0314-w/opentypeless

⭐ 737 · Rust · MIT · 推送 2026-12-13 · [GitHub](https://github.com/tover0314-w/opentypeless) · [官网](https://www.opentypeless.com/en) · 组织维护 · 中文 README

**开源跨平台 AI 语音输入工具：按键说话即得润色文本**

OpenTypeless 是运行于 macOS/Windows/Linux 的桌面语音输入应用：按热键说话后，将语音转录并交由配置的 LLM 润色，再以键盘模拟或剪贴板方式插入当前应用。提供听写、翻译、选中文本改写、一键语音问答（Ask Anything）四类工作流，支持按活跃应用本地检测调整文风、本地词典与纠错规则、多语言界面。语音识别与润色模型可分别配置为托管云、自带 API key 或本地自托管端点。听写与问答历史、词典本地存储；云端备份为手动操作。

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

- 听写/翻译/选中文本改写/一键语音问答四类工作流
- 语音识别与 LLM 润色分别可配：托管云、自带 key 或本地端点
- 本地检测活跃应用并按应用映射文风（app-aware writing）
- 本地词典、纠错规则及导入/导出，20+ 翻译目标语言

## 适用场景

- 在邮件、聊天、文档、工单等任意应用中语音输入并自动润色
- 按热键对选中文本下达改写、摘要或翻译指令
- 不打开聊天应用直接语音提问获得一次性回答
- 需要自带 API key 或本地模型端点的语音听写方案

## 场景标签

`语音识别` `AI 写作` · 领域:内容生成

## 证据(README 行号)

> L9:  Open-source alternative to Wispr Flow and Superwhisper for AI voice input, rewriting, and voice Q&A on macOS, Windo
> L111: Configure speech recognition and AI rewriting separately. Use managed Cloud, your own provider keys, or compatible
> L77: Ask Anything is a shortcut-first voice Q&A flow, not a chat tab. Press the Ask Anything hotkey, speak a question, s

## 星数曲线

```mermaid
xychart-beta
    title "tover0314-w/opentypeless 星数(近 22 点)"
    x-axis ["2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17"]
    y-axis "stars" 682 --> 742
    line [687, 691, 692, 695, 696, 699, 703, 705, 710, 711, 713, 717, 718, 719, 721, 723, 725, 728, 732, 733, 737, 737]
```

2026-11-18 687 → 2026-12-17 737（+50）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-04 · 置信度 mid · 依据 README sha `49a9fb59dce0` · [字段定义](../../DATASET.md)*
