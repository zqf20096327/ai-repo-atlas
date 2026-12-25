# Falke1-1/Falke-Code

⭐ 4 · Kotlin · NOASSERTION · 推送 2026-12-24 · [GitHub](https://github.com/Falke1-1/Falke-Code) · 个人维护

**Android 上的自主移动 AI 编程 agent，基于 4M-token 长上下文**

原生 Kotlin/Compose Android 应用，将手机变为完整的编程 agent：在设备端运行 agent 循环，读写项目文件、执行沙箱 shell 命令、通过 JGit 提交推送、支持 USB OTG/SD 卡存储、免提交互语音循环，以及相机照片直传多模态模型（离线 OCR 兜底）。围绕 SubQ Savant 1.4 的 4M-token 上下文设计，不使用 RAG 或分块，通过前缀缓存、80% 自动摘要、动态模型限制等上下文工程手段在手机上处理仓库级任务。面向需要在移动设备上完成从任务到 Git commit 的开发者。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 设备端完整 agent 循环：20+ 本地工具、沙箱 shell、JGit 全套 Git 操作
- 围绕 4M-token 上下文：单会话无 RAG/嵌入索引，95.1% 前缀缓存命中率（自述压测数据）
- 免提语音循环：流式 STT、ElevenLabs/Edge/Google TTS、国产 ROM 自动 Whisper 兜底
- 流式 reasoning_content 展示、Auto/Fast/Deep 思考模式与远程 MCP 服务器接入

## 适用场景

- 在手机上从任务直接生成代码并提交 Git commit
- 用语音免提方式驱动 agent 完成编程任务
- 通过相机拍照向多模态模型提问或识别内容
- 单会话内跨整个仓库读写文件并执行构建命令

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L10:  An autonomous mobile AI coding agent for Android, built around a 4M-token context.
> L18: Falke Code is a native Android application that turns a phone into a real coding agent, not a chat viewer. It runs 
> L20: It is powered by the **SubQ API** and the **SubQ Savant 1.4** model with an **ultra-long 4M-token context window** 

## 星数曲线

```mermaid
xychart-beta
    title "Falke1-1/Falke-Code 星数(近 2 点)"
    x-axis ["2026-12-21", "2026-12-25"]
    y-axis "stars" 3 --> 5
    line [4, 4]
```

2026-12-21 4 → 2026-12-25 4（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-22 · 置信度 high · 依据 README sha `c351de6cc684` · [字段定义](../../DATASET.md)*
