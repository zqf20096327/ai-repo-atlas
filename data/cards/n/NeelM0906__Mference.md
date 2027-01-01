# NeelM0906/Mference

⭐ 133 · Swift · MIT · 推送 2026-12-31 · [GitHub](https://github.com/NeelM0906/Mference) · [官网](https://mference.app/) · 个人维护

**在 Mac 本地运行模型的私人 AI 助手应用**

面向 Mac 用户的本地 AI 助手：聊天、基于文件内容问答与检索（含 CSV/TSV 行级匹配）、图片扫描、邮件草拟、日历/待办、笔记与会议转录、网页搜索（内置 SearXNG）以及 MCP 连接。自带 Swift + Metal 推理引擎，经 llama.cpp 运行 GGUF 模型；每轮对话选择一个模型，切换即卸载。要求 Apple silicon、16 GB 以上内存与 macOS 26+；提供签名公证的 dmg 下载与离线安装包，也可从源码构建。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 自带 Swift + Metal 引擎，通过 llama.cpp 运行 GGUF 模型
- 按文件内容查找与问答，答案附带引用文件
- 内置 SearXNG 网页搜索并输出编号来源
- 提供 Engine API 与本地 OpenAI 兼容服务器

## 适用场景

- 在本地与个人文件、笔记、邮件内容对话
- 按语义与关键词在 Mac 上查找文件、图片与音视频内容
- 让 AI 起草邮件回复并逐条审核后发送
- 扫描收据并导出为电子表格字段

## 场景标签

`AI 助手` `文档问答` · 领域:对话与助手

## 证据(README 行号)

> L5:  Truly private AI, on your Mac.
> L7:  Mference runs the assistant on your Mac. You choose which folders to index,
> L122: exercise the GGUF engine the app and server share through `MferenceEngine`

## 星数曲线

```mermaid
xychart-beta
    title "NeelM0906/Mference 星数(近 8 点)"
    x-axis ["2026-12-05", "2026-12-07", "2026-12-10", "2026-12-18", "2026-12-25", "2026-12-27", "2026-12-31", "2027-01-01"]
    y-axis "stars" 129 --> 135
    line [130, 131, 133, 134, 133, 132, 133, 133]
```

2026-12-05 130 → 2027-01-01 133（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-31 · 置信度 high · 依据 README sha `66c8be73635d` · [字段定义](../../DATASET.md)*
