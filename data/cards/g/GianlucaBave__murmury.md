# GianlucaBave/murmury

⭐ 44 · Python · GPL-3.0 · 推送 2026-12-25 · [GitHub](https://github.com/GianlucaBave/murmury) · [官网](https://murmury.pages.dev) · 个人维护

**会议通话中隐藏于屏幕共享、基于自有文档实时生成答案的桌面助手**

面向 Mac 与 Windows 的开源通话音频工具：通过 ScreenCaptureKit 在本地捕获通话音频，用 Whisper 在本机转录，仅将问题文本连同用户文档送至所选模型，答案窗口不被屏幕共享捕获（NSWindowSharingNone）。支持 PDF/Excel/Word/字幕等多种文档，每条答案标注出处，文档未覆盖时明示而非猜测。答案仅在本端可见，无机器人入会，退出后不保存记录；模型可用云端 API、本地 Ollama/LM Studio 或企业自建 OpenAI 兼容服务器。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `viral` | GPL-3.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 答案窗口经测量 0 像素出现在 ScreenCaptureKit/screencapture/CGWindowListCreateImage 捕获中
- Whisper 本地转录，音频不出本机；Ollama/LM Studio 本地模型时数据完全离线
- 支持 Claude/OpenAI/Gemini/Grok/Groq/Mistral/OpenRouter 与本地或企业自建模型
- 答案逐条标注文档出处（页/表/单元格/时间戳），可点击打开到引用位置

## 适用场景

- 投资人通话或客户演示前，把商业计划书/产品规格放入工具以便时回答
- 谈判通话中实时检索合同条款
- 本地模型场景下完全离线的会议问答

## 场景标签

`文档问答` · 领域:知识与检索

## 证据(README 行号)

> L38: **A harness, not another AI.** Murmury is an audio harness for calls: it takes the call's audio, transcribes
> L42: **Your AI, your choice.** Use your own key for Claude, OpenAI, Gemini, Grok (xAI), Groq, Mistral or

## 星数曲线

```mermaid
xychart-beta
    title "GianlucaBave/murmury 星数(近 10 点)"
    x-axis ["2026-11-27", "2026-12-02", "2026-12-03", "2026-12-10", "2026-12-13", "2026-12-16", "2026-12-18", "2026-12-24", "2026-12-25", "2026-12-26"]
    y-axis "stars" 29 --> 45
    line [30, 31, 33, 34, 36, 37, 39, 42, 44, 44]
```

2026-11-27 30 → 2026-12-26 44（+14）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-21 · 置信度 high · 依据 README sha `bdbaa96b16e4` · [字段定义](../../DATASET.md)*
