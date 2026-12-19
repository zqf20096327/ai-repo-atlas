# mrviduus/textstack

⭐ 33 · TypeScript · AGPL-3.0 · 推送 2026-12-19 · [GitHub](https://github.com/mrviduus/textstack) · [官网](https://textstack.app/) · 个人维护

**面向读者的电子书阅读器，支持选词解释、AI 助手讨论与词汇复习**

TextStack 是一个支持 EPUB、MOBI、AZW3、FB2、CBZ、PDF 的免费阅读器，提供 Kindle 风格的阅读界面、书签、高亮、阅读统计与 TTS 朗读。查过的词按句子保存并以上间隔重复复习，每周复习量有上限。核心 AI 机制是它同时作为 MCP 服务器：用户已有的助手（Claude、ChatGPT、Cursor）可检索书库、朗读当前章节，并把结论保存回书中的高亮、章节评论与词汇表。提供 Web、Android 与自托管部署；许可证为 AGPL v3。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `viral` | AGPL-3.0 |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 选中短语生成结合书籍上下文的解释或翻译
- 作为 MCP 服务器，让 Claude/ChatGPT/Cursor 读取并讨论书库
- 生词按句子保存并以上间隔重复复习
- 支持离线阅读与跨设备进度同步

## 适用场景

- 阅读技术书籍时选中难懂术语获取上下文解释
- 用自己已有的 AI 助手讨论章节内容并把结论存回书中
- 积累生词并做间隔重复复习
- 自托管个人书库并离线阅读

## 场景标签

`语音合成` · 领域:内容生成

## 证据(README 行号)

> L7: Free reader for real books. Look up and explain what you don't understand, discuss it with your own AI assistant, sa
> L37: TextStack is a Model Context Protocol server, so an assistant you already use (Claude, ChatGPT, Cursor) can work wi

## 星数曲线

```mermaid
xychart-beta
    title "mrviduus/textstack 星数(近 3 点)"
    x-axis ["2026-11-20", "2026-12-06", "2026-12-19"]
    y-axis "stars" 31 --> 34
    line [32, 33, 33]
```

2026-11-20 32 → 2026-12-19 33（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `cbaefab36e8a` · [字段定义](../../DATASET.md)*
