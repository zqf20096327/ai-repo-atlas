# NeelM0906/Mference

⭐ 134 · Swift · NOASSERTION · 推送 2026-12-23 · [GitHub](https://github.com/NeelM0906/Mference) · [官网](https://neelm0906.github.io/Mference/) · 个人维护

**在 Mac 本地运行的私人 AI 助手：对话、文件检索、邮件、日历与笔记**

面向 Mac 用户的本地 AI 应用，无需账号即可开始问答。功能包括：与文件内容对话并返回引用文件、按内容查找文件（词匹配与语义匹配，⌥Space 全局唤起）、图像扫描读取票据、经 SearXNG 的联网搜索并给出编号来源、日历/提醒事项集成、笔记与会议转写、邮件草拟（按下发送前不发出）。模型每次对话加载一个，切换即卸载；自带 Swift + Metal 引擎，索引与小搜索模型留在本地。要求 Apple silicon、16 GB 及以上内存、macOS 26+。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `None` |  |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 自带 Swift + Metal 推理引擎，离线安装包含默认模型 Gemma 4 12B 与图像编码器
- 文件内容语义搜索（图片/视频/音频内容可开），索引与小搜索模型留在本地
- 内置 SearXNG 元搜索引擎提供带编号来源的联网搜索，离线模式一并关闭
- 邮件草拟、会议转写（带说话人标签）、票据扫描等本地处理功能

## 适用场景

- 在不联网的前提下与本地文档、笔记进行问答
- 按内容含义查找 Mac 上的文件、截图和照片
- 让 AI 阅读邮件草拟回复，自己审核后再发送
- 把会议录音转写为带决策与行动项的摘要

## 场景标签

`AI 助手` `文档问答` `语义搜索` `语音识别` · 领域:对话与助手

## 证据(README 行号)

> L5:  Truly private AI, on your Mac.
> L29: - **Chat with your files.** Ask about what's in your files, like a lease, a
> L38:  model stay on your Mac.

## 星数曲线

```mermaid
xychart-beta
    title "NeelM0906/Mference 星数(近 5 点)"
    x-axis ["2026-12-05", "2026-12-07", "2026-12-10", "2026-12-18", "2026-12-24"]
    y-axis "stars" 129 --> 135
    line [130, 131, 133, 134, 134]
```

2026-12-05 130 → 2026-12-24 134（+4）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-24 · 置信度 high · 依据 README sha `f0f8460f636d` · [字段定义](../../DATASET.md)*
