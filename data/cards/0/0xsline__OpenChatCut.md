# 0xsline/OpenChatCut

⭐ 3,533 · TypeScript · AGPL-3.0 · 推送 2026-12-02 · [GitHub](https://github.com/0xsline/OpenChatCut) · [官网](https://openchatcut.com) · 个人维护 · 中文 README

**开源本地优先的对话式 AI 视频剪辑器，带多轨时间线**

基于 Electron/React/Remotion 的桌面视频编辑器，定位为 ChatCut 的开源替代品（AGPL）。将对话式 agent 与专业多轨时间线放在同一工作区：内置 agent 与经 MCP 接入的 Codex/Claude Code 共享同一套编辑工具，编辑以提案形式写入真实轨道、片段、转场与字幕，可继续手动修改、撤销与保存版本。提供词级转写的文本剪辑、WebGL 特效与 LUT、Motion Graphics 模板、图像/视频/语音/音乐生成任务，导出 MP4、音频、字幕与 FCPXML。项目和媒体默认留在本机，API key 可在设置中配置，未配置的功能显式报告缺失而不影响本地编辑。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `viral` | AGPL-3.0 |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 内置 agent 与外部 MCP agent 共享同一套编辑工具
- 多轨时间线：转场、特效、LUT、关键帧，所有 AI 编辑写入真实项目可撤销
- 词级转写驱动的文本剪辑、自动字幕与说话人处理
- 提供 macOS/Windows/Linux 桌面安装包及源码、Docker 运行方式

## 适用场景

- 通过文字描述让 agent 完成粗剪、转场、配乐并保留手动微调空间
- 口播/访谈视频按转写文本删除错误、停顿并自动生成字幕
- 用 Claude Code 或 Codex 通过 MCP 检查和修改真实剪辑工程
- 制作短视频与社媒内容后经 agent 发布到各平台

## 场景标签

`图像视频处理` · 领域:感知与多模态

## 证据(README 行号)

> L45: OpenChatCut is an **open-source ChatCut alternative**: a video editor that brings **conversational agents** and **p
> L57: - 🤖 **Agent-native**: the built-in agent and external MCP agents share the same editing tools.
> L63: - 📦 **Production-ready exports**: MP4, audio, captions, FCPXML, and complete project data.

## 星数曲线

```mermaid
xychart-beta
    title "0xsline/OpenChatCut 星数(近 27 点)"
    x-axis ["2026-11-08", "2026-11-10", "2026-11-11", "2026-11-12", "2026-11-13", "2026-11-14", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-08"]
    y-axis "stars" 2941 --> 3565
    line [2993, 3044, 3066, 3085, 3102, 3118, 3129, 3151, 3176, 3199, 3227, 3243, 3255, 3272, 3290, 3331, 3351, 3373, 3389, 3409, 3427, 3456, 3473, 3485, 3500, 3513, 3513]
```

2026-11-08 2,993 → 2026-12-08 3,513（+520）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-04 · 置信度 high · 依据 README sha `c4f045246028` · [字段定义](../../DATASET.md)*
