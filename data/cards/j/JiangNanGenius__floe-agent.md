# JiangNanGenius/floe-agent

⭐ 594 · Swift · MPL-2.0 · 推送 2026-12-24 · [GitHub](https://github.com/JiangNanGenius/floe-agent) · [官网](https://www.floe-agent.com/) · 个人维护 · 中文 README

**以 iPad 为核心的开源设备端 AI 工作台，用户自带模型生成并编辑文件**

Floe Agent 是跨 iOS/iPadOS、Android、Mac 与 Windows 预览版的开源 AI 工作区应用：连接支持工具调用的模型后，通过对话生成并编辑文件、运行 shell/Python/Node.js 命令与本地 web 服务器，依托设备端 Linux 运行时；还提供 Notes/Office 编辑、2D/3D 与 CAD、画布媒体、语音会议转录、Skill Hub 与 MCP 等工作区。采用 BYOK 模式，维护者不提供模型 API 或托管；各平台功能与版本存在差异，iOS GitHub 构建需自行签名。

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

- BYOK 接入自有云模型，iOS/iPadOS 另支持 Apple 系统模型与 Beta 本地模型端侧推理
- 设备端 Linux 运行时内运行 shell、Python、Node.js 与本地 web 服务器
- 2D 图纸与原生 3D/CAD 编辑、Notes PDF 批注、DOCX/XLSX/PPTX 编辑
- Skill Hub 技能发现与 MCP/自动化服务接入，任务可按计划生成与续接

## 适用场景

- 在 iPad 上通过对话生成可离线打开编辑的网页与文档
- 在设备端 Linux 环境中写代码、跑命令并预览结果
- 用 Apple Pencil 批注 PDF 并就选区提问
- 进行参数化 CAD、视频剪辑、远程开发与多智能体评审等工作流

## 场景标签

`AI 助手` `编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L19: Floe is an open-source AI workspace. Connect a model that supports tools, start a task on iPad and choose an empty 
> L139: For AI, connect your own cloud provider using an API key (**BYOK: bring your own key**). Supported iOS/iPadOS devi
> L141: Cloud model requests go directly to the provider you configure; supported local models perform inference on your d

## 星数曲线

```mermaid
xychart-beta
    title "JiangNanGenius/floe-agent 星数(近 24 点)"
    x-axis ["2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-25"]
    y-axis "stars" 474 --> 660
    line [489, 495, 502, 509, 528, 539, 552, 563, 570, 582, 594, 611, 628, 631, 634, 640, 645, 609, 619, 620, 621, 593, 594, 594]
```

2026-11-26 489 → 2026-12-25 594（+105）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-25 · 置信度 high · 依据 README sha `c93f058c5362` · [字段定义](../../DATASET.md)*
