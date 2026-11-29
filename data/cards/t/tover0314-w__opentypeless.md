# tover0314-w/opentypeless

⭐ 710 · Rust · MIT · 推送 2026-11-28 · [GitHub](https://github.com/tover0314-w/opentypeless) · [官网](https://www.opentypeless.com) · 组织维护 · 中文 README

**跨平台开源 AI 语音输入工具：按热键说话即得润色文本**

基于 Tauri 的跨平台桌面语音输入应用，覆盖听写、翻译、选中文本改写和一次性语音问答四类工作流。核心机制包括：本地检测当前应用并按场景调整文风的应用感知写作、可切换的语音意图路由（英/简中/繁中）、本地词典与纠错规则、可搜索的本地历史。语音识别与 AI 润色的模型分别配置，支持托管 Cloud、自带密钥（BYOK）及兼容的本地/自托管端点。App 级安装与平台支持信息在 Releases 页给出；全局快捷键与文本插入依赖操作系统的权限设置。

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

- 按热键说话生成润色文本，支持听写/翻译/选中文本改写/Ask Anything 四类工作流
- 本地应用检测与按 App 的风格映射，应用感知写作
- 语音识别与 LLM 润色分别配置，支持 Cloud/BYOK/本地自托管端点
- 本地词典、纠错规则导入导出与本地历史搜索

## 适用场景

- 在邮件、聊天、文档等任意应用中语音输入并自动整理成文
- 用语音对选中文本下达改写、摘要或翻译指令
- 按热键快速提一个语音问题并读取简短 AI 回答
- 需要自带 API 密钥或本地端点接入的语音听写用户

## 场景标签

`语音识别` · 领域:感知与多模态

## 证据(README 行号)

> L9:  Open-source alternative to Wispr Flow and Superwhisper for AI voice input, rewriting, and voice Q&A on macOS, Windo
> L11:  Press a hotkey, speak naturally, and get clean text in the app you are already using.
> L104: Configure speech recognition and AI rewriting separately. Use managed Cloud, your own provider keys, or compatible

## 星数曲线

```mermaid
xychart-beta
    title "tover0314-w/opentypeless 星数(近 22 点)"
    x-axis ["2026-10-27", "2026-10-28", "2026-10-29", "2026-10-30", "2026-11-01", "2026-11-02", "2026-11-06", "2026-11-08", "2026-11-10", "2026-11-11", "2026-11-12", "2026-11-13", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-28", "2026-11-29"]
    y-axis "stars" 629 --> 717
    line [641, 644, 645, 647, 648, 651, 636, 671, 673, 676, 679, 684, 685, 687, 691, 692, 695, 696, 699, 703, 705, 710]
```

2026-10-27 641 → 2026-11-29 710（+69）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-29 · 置信度 mid · 依据 README sha `90286631a083` · [字段定义](../../DATASET.md)*
