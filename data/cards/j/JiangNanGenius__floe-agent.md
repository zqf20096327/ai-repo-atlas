# JiangNanGenius/floe-agent

⭐ 609 · Swift · MPL-2.0 · 推送 2026-12-15 · [GitHub](https://github.com/JiangNanGenius/floe-agent) · [官网](https://www.floe-agent.com/) · 个人维护 · 中文 README

**iPad 优先的设备端 AI 工作台，BYOK 接自己的模型**

面向 iOS/iPadOS（优先）、Android 与 Mac 的开源 AI 工作台应用，用户通过 BYOK 自带 API key 接入云模型，或使用 Apple 系统模型与下载的本地模型（Beta）。功能覆盖设备端 Linux 运行时运行 shell/Python/Node.js、代码生成与预览、Git、PDF 批注、DOCX/XLSX/PPTX 编辑、2D/3D 与 CAD、画布媒体、语音会议转写、MCP 与 Skill Hub。iOS/iPadOS 26+ 才可用，Android 需 9+ ARM64，Mac 需 Apple silicon 与 macOS 15+。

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

- 设备端 Linux 环境运行 shell、Python、Node.js 与本地 web 服务器
- BYOK 自带 API key，云请求直连配置的提供商，维护方不提供模型 API
- iPadOS 上原生 2D/3D/CAD 编辑与工作助手
- MCP 连接与 Skill Hub 技能依赖/版本管理

## 适用场景

- 在 iPad 上生成并预览网站、编辑 HTML 后即时刷新查看
- 用 Apple Pencil 批注 PDF 并就选中内容询问文档助手
- 在设备端 Linux 里跑命令与脚本做开发任务
- 用自带技能和 MCP 服务搭建自动化工作流

## 场景标签

`工作流自动化` `代码生成` `AI 助手` `语音识别` · 领域:效率与自动化

## 证据(README 行号)

> L3:  An open-source AI workspace for code, documents and design. Bring your own model.
> L120: For AI, connect your own cloud provider using an API key (**BYOK: bring your own key**). Supported iOS/iPadOS devi
> L122: Cloud model requests go directly to the provider you configure; supported local models perform inference on your d

## 星数曲线

```mermaid
xychart-beta
    title "JiangNanGenius/floe-agent 星数(近 23 点)"
    x-axis ["2026-11-17", "2026-11-18", "2026-11-21", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16"]
    y-axis "stars" 438 --> 663
    line [456, 457, 458, 461, 477, 489, 495, 502, 509, 528, 539, 552, 563, 570, 582, 594, 611, 628, 631, 634, 640, 645, 609]
```

2026-11-17 456 → 2026-12-16 609（+153）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-15 · 置信度 high · 依据 README sha `3e2d97584adb` · [字段定义](../../DATASET.md)*
