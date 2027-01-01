# NeelM0906/Mference

⭐ 133 · Swift · MIT · 推送 2026-12-31 · [GitHub](https://github.com/NeelM0906/Mference) · [官网](https://mference.app/) · 个人维护

**Mac 本地隐私 AI 助手：文件检索、邮件草稿、会议转录**

面向 Apple silicon Mac 的本地 AI 助手应用，在设备上运行模型，无需账号。功能包括文件夹索引与语义文件搜索、带来源引用的文件问答、图片扫描、带编号来源的联网搜索（内置 SearXNG）、日历与提醒事项问答、带说话人标签的会议录音与音频转录、邮件草稿、订阅退订等 Skills，以及 MCP 工具连接。提供多档模型按内存选择（8/16/32 GB），另有离线安装器；开发者可用 Xcode/SwiftPM 从源码构建。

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

- 本地运行 GGUF 模型（基于 llama.cpp 引擎），索引与搜索模型留在本机
- 按 Mac 内存提供 Pico 3.7B / Mezzo 12B / 15B / 35B / 30B 多档模型
- 文件问答返回所用文件与编号来源，支持 CSV/TSV 行级核对
- 内置 SearXNG 联网搜索与 MCP 工具连接，支持离线模式

## 适用场景

- 在 Mac 上本地检索和问答自己的文件与笔记
- 离线转录会议并生成决议与待办清单
- 本地起草邮件回复并逐条审核后发送
- 不联网状态下使用自带模型的助手功能

## 场景标签

`AI 助手` `知识库管理` · 领域:对话与助手

## 证据(README 行号)

> L5:  Truly private AI, on your Mac.
> L7:  Mference runs the assistant on your Mac. You choose which folders to index,
> L31: - **Chat with your files.** Ask about what's in your files, like a lease, a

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
*卡片 v1 · prompt 1.4 · 生成 2027-01-01 · 置信度 high · 依据 README sha `49c1d224e64e` · [字段定义](../../DATASET.md)*
