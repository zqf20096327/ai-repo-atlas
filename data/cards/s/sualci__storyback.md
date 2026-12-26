# sualci/storyback

⭐ 6 · C · MIT · 推送 2026-12-20 · [GitHub](https://github.com/sualci/storyback) · 个人维护

**为 PocketBook 阅读器生成无剧透读书进度摘要的应用**

运行在 PocketBook 电纸书上的原生应用：读取 EPUB 中用户已读部分（精确截断至阅读位置），发送给用户自选的 AI 服务生成剧情回顾、人物清单与停顿处场景，随后续读可一键更新摘要。支持 Gemini、OpenRouter、任何 OpenAI 兼容服务及本地模型；无服务器、无账号、无遥测。安装为 .app 文件，需 firmware 6.8+；源码构建需官方 PocketBook SDK B300 6.8。仅列出进行中书籍（已读至少 5 页），上限 30 本。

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

- 按精确阅读位置截断文本，避免剧透；位置无法验证时不发送
- 支持 Gemini 免费层、OpenRouter 免费模型、OpenAI 兼容服务与本地 AI（Ollama/LM Studio）
- 摘要保存后可离线重读，续读后一键更新
- 应用内检查更新，经 SHA-256 校验后安装

## 适用场景

- 换回读到一半的书前快速恢复剧情记忆
- 多本并行阅读时随时回顾任一本的进度
- 用家里的本地模型处理书籍文本以保护隐私

## 场景标签

 · 领域:阅读/消费电子工具

## 证据(README 行号)

> L14: **StoryBack** is a native app for PocketBook e-readers that helps you get back into a book you left half-read.
> L15: It asks the AI of your choice for a recap of **what you have read up to your exact position**, and nothing
> L28:  Your AI sums it up: the plot so far, the main characters and the scene where you stopped.

## 星数曲线

```mermaid
xychart-beta
    title "sualci/storyback 星数(近 4 点)"
    x-axis ["2026-12-10", "2026-12-12", "2026-12-25", "2026-12-26"]
    y-axis "stars" 2 --> 7
    line [3, 5, 6, 6]
```

2026-12-10 3 → 2026-12-26 6（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-10 · 置信度 high · 依据 README sha `a0f85bb397a0` · [字段定义](../../DATASET.md)*
