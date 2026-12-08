# NeelM0906/Mference

⭐ 131 · Swift · NOASSERTION · 推送 2026-12-06 · [GitHub](https://github.com/NeelM0906/Mference) · [官网](https://neelm0906.github.io/Mference/) · 个人维护

**Mac 端本地 AI 应用：与文件对话、按内容找文件、邮件日历笔记**

面向 Apple Silicon Mac 的本地 AI 应用，内置自研 Swift + Metal 推理引擎和经 llama.cpp 运行多类模型（Quick 5B 以下、Deep 27B 稠密、MoE 大模型）。功能包括：与本地文件对话并返回出处、按文件内容语义搜索（⌥Space 全局唤起）、图片扫描识别、经内置 SearXNG 的联网搜索（带编号来源）、与 Reminders 同步的日历与待办、笔记中的会议转录与邮件回复草稿。数据保留在本地，离线模式可关闭联网搜索与模型下载。安装提供 dmg 下载、终端一行脚本与源码构建（需 Xcode 26）三种方式，预发布版本。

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

- 自研 Swift + Metal 引擎与内嵌 llama.cpp 双后端，模型全部本地运行
- 按内容查找文件：词匹配即时显示、语义匹配跟进
- 内置 SearXNG 元搜索引擎，联网回答带编号来源
- 邮件按用户语气起草回复，发送前需确认

## 适用场景

- 在 Mac 上与租约、报价单、笔记等本地文件对话并获取出处
- 按图片/文档内容语义检索本地文件
- 会议录音转录并提取决定事项与行动项
- 完全离线环境下使用本地模型助手

## 场景标签

`AI 助手` `文档问答` `语义搜索` `推理引擎` · 领域:对话与助手

## 证据(README 行号)

> L6:  Run several models and pick the right one for the job. Chat with your files,
> L28: - **Chat with your files.** Ask about what's in your files, like a lease, a
> L159: The app runs on `MferenceEngine`, which serves every model through one API

## 星数曲线

```mermaid
xychart-beta
    title "NeelM0906/Mference 星数(近 3 点)"
    x-axis ["2026-12-05", "2026-12-07", "2026-12-08"]
    y-axis "stars" 129 --> 132
    line [130, 131, 131]
```

2026-12-05 130 → 2026-12-08 131（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-07 · 置信度 high · 依据 README sha `cf2dc8a86f73` · [字段定义](../../DATASET.md)*
