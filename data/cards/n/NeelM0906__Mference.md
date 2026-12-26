# NeelM0906/Mference

⭐ 133 · Swift · MIT · 推送 2026-12-25 · [GitHub](https://github.com/NeelM0906/Mference) · [官网](https://neelm0906.github.io/Mference/) · 个人维护

**Mac 本地文件/邮件/日历问答的私有 AI 助手应用**

面向 macOS（Apple silicon、16 GB 以上内存）的本地 AI 助手应用：与文件内容对话、按内容检索文件、扫描图片、联网搜索（内置 SearXNG 并附编号来源）、日历与待办、笔记（含转写与会议摘要）、邮件草稿。使用在 Mac 上运行的本地模型（Gemma 4 12B 为默认，另有 MiniCPM5 15B、Swift-Qwen4 35B-A3B 可选），自研 Swift + Metal 推理引擎，索引与搜索模型保留在本机。提供签名公证的下载包，开发者可从源码构建。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 基于本地模型（Gemma 4 12B 默认，可换 MiniCPM5 15B / Swift-Qwen4 35B-A3B）的文件问答，回答附带所用文件来源
- 按文件内容检索（图片、视频、音频可开启），索引与搜索模型留在本机，支持 ⌥Space 全局调用
- 内置 SearXNG 联网搜索，答案带编号来源；离线模式可关闭搜索与模型下载
- 自带 Swift + Metal 推理引擎，共享 GGUF 引擎与 OpenAI 兼容本地服务器

## 适用场景

- 在不联网的情况下与本地文件、笔记、邮件内容对话并核对出处
- 按内容语义查找文件、截图和照片
- 扫描收据并自动填写字段
- 让 AI 依据日历回答本周安排并草拟邮件回复

## 场景标签

`AI 助手` `文档问答` · 领域:对话与助手

## 证据(README 行号)

> L7:  Mference runs the assistant on your Mac. You choose which folders to index,
> L29: - **Chat with your files.** Ask about what's in your files, like a lease, a
> L66: Choose one model per conversation. Switching unloads the current model.

## 星数曲线

```mermaid
xychart-beta
    title "NeelM0906/Mference 星数(近 6 点)"
    x-axis ["2026-12-05", "2026-12-07", "2026-12-10", "2026-12-18", "2026-12-25", "2026-12-26"]
    y-axis "stars" 129 --> 135
    line [130, 131, 133, 134, 133, 133]
```

2026-12-05 130 → 2026-12-26 133（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 high · 依据 README sha `9dfca7818c9d` · [字段定义](../../DATASET.md)*
