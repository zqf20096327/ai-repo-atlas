# NeelM0906/Mference

⭐ 134 · Swift · NOASSERTION · 推送 2026-12-16 · [GitHub](https://github.com/NeelM0906/Mference) · [官网](https://neelm0906.github.io/Mference/) · 个人维护

**Mac 端侧 AI 助手：本地模型与文件聊天、搜文件、扫图、转录**

面向 Apple Silicon Mac 用户的本地 AI 应用，提供文件问答（附引用文件）、按内容语义搜索文件与图片、图像扫描提取字段、通过内置 SearXNG 的可选联网搜索、日历/提醒/笔记集成、邮件草拟与带说话人标签的会议转录。推理由自有 Swift+Metal 引擎与进程内链接的 llama.cpp 两个后端承载，模型经应用内安装或终端脚本下载到 ~/llm-models。要求 macOS 26 及以上，32 GB 内存仅用于加载大型 MoE 模型；目前为 pre-release。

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

- 自有 Swift + Metal 引擎与进程内链接 llama.cpp 双后端，统一 API
- 文件内容语义搜索：词匹配即时显示、语义匹配随后返回（⌥Space 全局调起）
- 离线模式下全部功能可用，联网搜索与模型下载可关闭
- 提供 OpenAI 兼容本地服务器与命令行工具

## 适用场景

- 在不联网的 Mac 上与本地文档、笔记进行问答
- 按图片/文件内容查找文件，如凭据截图或合同条款
- 会议录音转录为带决策与行动项的纪要
- 本地草拟邮件回复，人工确认后发送

## 场景标签

`AI 助手` `知识库管理` `语义搜索` `推理引擎` · 领域:对话与助手

## 证据(README 行号)

> L6:  Run several models and pick the right one for the job. Chat with your files,
> L159: The app runs on `MferenceEngine`, which serves every model through one API
> L160: with two backends: Mference's own Swift and Metal runtime for `.gturbo`

## 星数曲线

```mermaid
xychart-beta
    title "NeelM0906/Mference 星数(近 5 点)"
    x-axis ["2026-12-05", "2026-12-07", "2026-12-10", "2026-12-18", "2026-12-23"]
    y-axis "stars" 129 --> 135
    line [130, 131, 133, 134, 134]
```

2026-12-05 130 → 2026-12-23 134（+4）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 high · 依据 README sha `98d994188c04` · [字段定义](../../DATASET.md)*
