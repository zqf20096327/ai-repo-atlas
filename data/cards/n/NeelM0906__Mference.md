# NeelM0906/Mference

⭐ 133 · Swift · NOASSERTION · 推送 2026-12-10 · [GitHub](https://github.com/NeelM0906/Mference) · [官网](https://neelm0906.github.io/Mference/) · 个人维护

**Mac 本地 AI 应用：与文件对话、按内容找文件、邮件日历笔记**

面向 Mac 用户的本地 AI 应用，在设备上运行多个模型（Quick 5B 以下、Deep 27B 稠密、MoE 大模型，MoE 可从 SSD 流式读取专家参数）。功能包括：带来源引用的文件问答、按内容语义检索文件、图像扫描读取、经内置 SearXNG 的联网搜索、与系统日历/提醒同步的日程与待办、笔记与会议转写、邮件草拟（发送需确认）。引擎为自研 Swift + Metal 运行时与进程内链接的 llama.cpp 双后端，另提供 OpenAI 兼容本地服务器与 CLI。签名并公证的 dmg 分发，也可脚本或源码构建（源码需 Xcode 26）。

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

- 自研 Swift + Metal 运行时与 llama.cpp 双后端，统一 Engine API
- MoE 模型从 SSD 流式读取专家参数，32 GB Mac 可跑 35B-A3B
- 内置 SearXNG 联网搜索，离线模式一并关闭模型下载
- 文件检索的索引与小搜索模型保留在本地

## 适用场景

- 在本地与租约、报价单、笔记等文件问答并获来源
- 按内容语义查找图片、截图等文件
- 离线转写会议录音并提取决策与行动项
- 本地草拟邮件回复，确认后才发送

## 场景标签

`AI 助手` `语义搜索` `语音识别` · 领域:对话与助手

## 证据(README 行号)

> L5:  Truly private AI, on your Mac.
> L6:  Run several models and pick the right one for the job. Chat with your files,
> L24: - **Runs several models, all on your Mac.** Quick ones for everyday replies,
> L28: - **Chat with your files.** Ask about what's in your files, like a lease, a

## 星数曲线

```mermaid
xychart-beta
    title "NeelM0906/Mference 星数(近 4 点)"
    x-axis ["2026-12-05", "2026-12-07", "2026-12-10", "2026-12-11"]
    y-axis "stars" 129 --> 134
    line [130, 131, 133, 133]
```

2026-12-05 130 → 2026-12-11 133（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-09 · 置信度 high · 依据 README sha `0585ce55cc96` · [字段定义](../../DATASET.md)*
