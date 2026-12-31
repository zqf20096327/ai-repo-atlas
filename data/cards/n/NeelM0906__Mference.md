# NeelM0906/Mference

⭐ 133 · Swift · MIT · 推送 2026-12-30 · [GitHub](https://github.com/NeelM0906/Mference) · [官网](https://neelm0906.github.io/Mference/) · 个人维护

**Mac 本地运行的私人 AI 助手：对话文件、搜索、邮件、日历与笔记**

面向 Apple Silicon Mac 的本地 AI 应用，通过自有 Swift + Metal 推理引擎运行本地模型（Gemma 4 12B 默认，另有 MiniCPM5、Swift-Qwen4 35B-A3B 可选）。功能覆盖文件内容问答（带来源引用）、按内容找文件、图像扫描、经 SearXNG 的可选联网搜索、日历/待办、笔记与会议转录、邮件草拟。默认模型 7.5 GB 下载，16 GB 内存起步；提供签名公证的安装包，开发者可用 SwiftPM 从源码构建。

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

- 自有 Swift + Metal 引擎，模型在 Mac 上本地运行
- 文件内容问答与语义文件搜索，答案附带来源文件
- 应用内捆绑 SearXNG 元搜索引擎实现可选联网检索
- 邮件草拟、会议转录与待办/日历同步等本地集成

## 适用场景

- 在本机上与租约、报价单、笔记等文件对话并核对来源
- 按图片或文档内容搜索 Mac 中的文件

## 场景标签

`AI 助手` `文档问答` · 领域:对话与助手

## 证据(README 行号)

> L5:  Truly private AI, on your Mac.
> L7:  Mference runs the assistant on your Mac. You choose which folders to index,
> L29: - **Chat with your files.** Ask about what's in your files, like a lease, a

## 星数曲线

```mermaid
xychart-beta
    title "NeelM0906/Mference 星数(近 7 点)"
    x-axis ["2026-12-05", "2026-12-07", "2026-12-10", "2026-12-18", "2026-12-25", "2026-12-27", "2026-12-31"]
    y-axis "stars" 129 --> 135
    line [130, 131, 133, 134, 133, 132, 133]
```

2026-12-05 130 → 2026-12-31 133（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-28 · 置信度 high · 依据 README sha `d8289ae6d940` · [字段定义](../../DATASET.md)*
