# NeelM0906/Mference

⭐ 131 · Swift · NOASSERTION · 推送 2026-12-06 · [GitHub](https://github.com/NeelM0906/Mference) · [官网](https://neelm0906.github.io/Mference/) · 个人维护

**Mac 本地私有 AI 应用：与文件/邮件/日历对话问答**

面向 Apple Silicon Mac 的本地 AI 应用，运行多个模型（默认 Qwen3.5-4B，另有 27B 稠密模型与 MoE 模型）支持文件问答、按内容找文件、图片扫描、可选 SearXNG 联网搜索、日历/待办同步、笔记转写与邮件草稿，数据留在本机。自带 Swift + Metal 推理引擎，GGUF 文件通过内嵌 llama.cpp 运行；提供 dmg 安装包、终端脚本与源码构建（需 Xcode 26），当前为 pre-release。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 多模型本机运行，加载前显示内存占用，支持从 SSD 流式读取 MoE 专家
- 按内容语义检索文件，索引与小型搜索模型留在本机
- 内置 SearXNG 元搜索引擎，联网回答带编号来源
- 自研 Swift + Metal 引擎，同一 API 双后端（.gturbo / llama.cpp）

## 适用场景

- 在 Mac 上离线与自己的文件、笔记、邮件对话问答
- 按内容含义查找本地文件与照片
- 本地转写会议录音并提取决定与行动项
- 起草邮件回复，按发送键前不出本机

## 场景标签

`AI 助手` `知识库管理` `语义搜索` · 领域:对话与助手

## 证据(README 行号)

> L6:  Run several models and pick the right one for the job. Chat with your files,
> L24: - **Runs several models, all on your Mac.** Quick ones for everyday replies,
> L162: with two backends: Mference's own Swift and Metal runtime for `.gturbo`

## 星数曲线

```mermaid
xychart-beta
    title "NeelM0906/Mference 星数(近 2 点)"
    x-axis ["2026-12-05", "2026-12-07"]
    y-axis "stars" 129 --> 132
    line [130, 131]
```

2026-12-05 130 → 2026-12-07 131（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-06 · 置信度 high · 依据 README sha `9543b3499646` · [字段定义](../../DATASET.md)*
