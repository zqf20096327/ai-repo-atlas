# QwenLM/Qwen-MM-Plugins

⭐ 3,253 · Python · Apache-2.0 · 推送 2026-12-08 · [GitHub](https://github.com/QwenLM/Qwen-MM-Plugins) · 组织维护 · 中文 README

**让任意 agent harness 具备原生多模态能力的 Qwen 插件集**

Qwen 团队发布的插件体系，以 Skill + 可选 MCP server 的形式为各类 agent harness 附加多模态能力：本地读取图像/视频帧/文档/3D 模型（core）、长视频记忆与问答、媒体生成与剪辑、驱动 Blender/FreeCAD 做 3D 与参数化 CAD、医学 NIfTI 影像切片、3D 空间推理、深度研究报告等。能力按模型族分组，部分依赖 DashScope 密钥及 ffmpeg/Node/Blender 等外部组件。提供面向 agent 的指引安装与面向用户的 curl 引导安装脚本，支持更新与本地源码安装、Windows/WSL2。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 每个能力独立安装为 Skill + 可选 MCP server（qwen-mm-plugins-<capability>）
- core 插件默认本地原生读取图像/视频/文件，无需 API key
- 覆盖视频记忆、生成剪辑、3D 建模/CAD、医学影像、语音转写等能力
- 引导安装器支持 Claude Code、Codex、Qwen Code、Gemini CLI 等多种 harness

## 适用场景

- 给 agent 添加本地图像/视频/文档/3D 文件的读取理解能力
- 把长视频教程转成图文 PDF 笔记或构建可检索的视频记忆
- 通过对话驱动 Blender/FreeCAD 进行 3D 建模与 CAD 建模
- 用 omni 系列插件做带说话人标签的音视频转写与深度研究报告

## 场景标签

`多模态` `语音识别` `图像生成` · 领域:内容生成

## 证据(README 行号)

> L5: Native multimodal plugins for Qwen models. Make any agent harness multimodal-native.
> L65: Each capability is installed independently as a **Skill** plus an optional **MCP server**, named
> L66: `qwen-mm-plugins-<capability>`. Pick by your agent's main model. We strongly recommend the `core`

## 星数曲线

```mermaid
xychart-beta
    title "QwenLM/Qwen-MM-Plugins 星数(近 24 点)"
    x-axis ["2026-11-24", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23"]
    y-axis "stars" 3203 --> 3257
    line [3207, 3210, 3212, 3214, 3216, 3226, 3227, 3229, 3232, 3231, 3235, 3236, 3235, 3238, 3239, 3238, 3239, 3241, 3245, 3246, 3248, 3251, 3253, 3253]
```

2026-11-24 3,207 → 2026-12-23 3,253（+46）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-11 · 置信度 high · 依据 README sha `34b27a101ad0` · [字段定义](../../DATASET.md)*
