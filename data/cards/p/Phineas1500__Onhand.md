# Phineas1500/Onhand

⭐ 38 · JavaScript · Apache-2.0 · 推送 2026-12-17 · [GitHub](https://github.com/Phineas1500/Onhand) · [官网](https://useonhand.com) · 个人维护

**浏览器 AI 阅读助手：在当前网页/PDF 上就地高亮答案**

Chrome/Firefox/Edge 浏览器扩展形式的上下文学习助手：用户在侧边栏就当前打开的页面、PDF 或文件提问，扩展定位相关位置、滚动、高亮并给出带上下文的解释，会话可保存并回放。运行时完全托管在扩展内，提供 Onhand Free（托管端点、每日用量上限）、OpenAI Codex 登录与自备 provider API key 三种认证方式，语音模式需 OpenAI Realtime API key。设置存于 chrome.storage.local，会话存于 IndexedDB。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 就地高亮：定位答案在页面/PDF 中的位置并附带解释与笔记
- 三种认证方式：Onhand Free（免 key、每日上限）、OpenAI Codex OAuth、provider API key
- 38 个浏览器工具覆盖内容提取、PDF 检索、高亮标注、标签页操作等
- 语音模式经 GPT-Live 1.1 对话复用同一 agent 与所选文本模型

## 适用场景

- 阅读论文/PDF 时就地提问并高亮依据段落
- 学习时让 AI 对当前页面内容出题测验
- 多标签研究中保存并回放带快照的问答会话

## 场景标签

`文档问答` · 领域:知识与检索

## 证据(README 行号)

> L3: Onhand is a contextual AI assistant for learning and research. The goal is to help users understand what is already 
> L14: - have Onhand point to the relevant place, scroll to it, highlight it, and explain it in context
> L75: - Provider API-key mode calls the selected provider directly from the extension runtime. Supported providers includ

## 星数曲线

```mermaid
xychart-beta
    title "Phineas1500/Onhand 星数(近 7 点)"
    x-axis ["2026-11-20", "2026-11-22", "2026-11-28", "2026-11-30", "2026-12-03", "2026-12-12", "2026-12-19"]
    y-axis "stars" 32 --> 39
    line [33, 34, 35, 36, 37, 38, 38]
```

2026-11-20 33 → 2026-12-19 38（+5）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `5e877468f981` · [字段定义](../../DATASET.md)*
