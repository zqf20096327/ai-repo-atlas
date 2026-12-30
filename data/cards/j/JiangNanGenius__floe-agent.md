# JiangNanGenius/floe-agent

⭐ 624 · Swift · MPL-2.0 · 推送 2026-12-29 · [GitHub](https://github.com/JiangNanGenius/floe-agent) · [官网](https://www.floe-agent.com/) · 个人维护 · 中文 README

**面向 iPadOS 的设备端开源 AI 工作台：自带模型生成可编辑文件**

开源的设备端 AI Agent 工作台，覆盖 iOS/iPadOS、Android 与 Mac/Windows/Linux 桌面，主打 iPadOS 体验。连接自带 API key 的模型后，可在项目内对话生成文件、编辑代码、运行命令：iOS/iPadOS 提供设备端 Linux 运行时、Python/Node.js、终端与 Git，另有 Notes 标注、Office 文件编辑、2D/原生 3D 编辑、画布媒体、语音会议转录与 Skill Hub。基础文件编辑无需模型即可使用；维护者不提供模型 API 或托管，本地模型可用性受设备内存限制。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MPL-2.0 |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- iOS/iPadOS 跨任务共享的设备端 Linux 运行时，支持 shell/Python/Node.js 与本地 Web 服务器
- BYOK 接入自有云端模型，iOS/iPadOS 可用 Apple 系统模型或 Beta 本地模型
- 原生 3D 编辑与 2D 图纸（iOS/iPadOS）、DOCX/XLSX/PPTX 工作区编辑
- Skill Hub 管理技能依赖版本并连接 MCP 与自动化服务

## 适用场景

- 在 iPad 上通过对话生成并继续编辑离线网页、计划文档等项目文件
- 在设备端 Linux 环境运行代码与命令完成开发任务
- 用 Apple Pencil 标注 PDF 并就选中内容向文档助手提问
- 组织画布素材，进行图像、视频、音频项目编辑与会议转录

## 场景标签

`AI 助手` `编码 Agent` `文档问答` · 领域:编码与开发

## 证据(README 行号)

> L19: Floe is an open-source AI workspace. Connect a model that supports tools, start a task on iPad and choose an empty 
> L139: For AI, connect your own cloud provider using an API key (**BYOK: bring your own key**). Supported iOS/iPadOS devi
> L141: Cloud model requests go directly to the provider you configure; supported local models perform inference on your d

## 星数曲线

```mermaid
xychart-beta
    title "JiangNanGenius/floe-agent 星数(近 23 点)"
    x-axis ["2026-12-01", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-30"]
    y-axis "stars" 517 --> 656
    line [528, 539, 552, 563, 570, 582, 594, 611, 628, 631, 634, 640, 645, 609, 619, 620, 621, 593, 594, 595, 605, 611, 624]
```

2026-12-01 528 → 2026-12-30 624（+96）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-30 · 置信度 high · 依据 README sha `80b063f9dc74` · [字段定义](../../DATASET.md)*
