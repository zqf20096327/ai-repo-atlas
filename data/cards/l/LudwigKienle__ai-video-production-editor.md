# LudwigKienle/ai-video-production-editor

⭐ 206 · TypeScript · GPL-3.0 · 推送 2026-12-05 · [GitHub](https://github.com/LudwigKienle/ai-video-production-editor) · [官网](https://github.com/LudwigKienle/ai-video-production-editor/releases/latest) · 个人维护

**给影人和 AI 艺术家的本地优先 AI 视频制作编辑器**

Electron + React 桌面应用，把剧本、导演阐述、分镜、生成镜头、时间线、调色与导出组织在同一本地项目文件夹中。用户自带 API key 接入多家图像/视频/音频生成服务，或通过 ComfyUI、Ollama、Draw Things 运行本地开源模型。提供 Auto 模式按镜头内容路由到不同模型，并暴露 MCP 工具让 Claude Code、Codex 等外部 agent 控制编辑器。核心采用 GPL-3.0 许可；本地 AI 路径可完全离线运行，不需要任何 key。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `viral` | GPL-3.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 剧本→导演→分镜→生成→剪辑→调色→导出的完整制作流程
- Auto 模式按镜头内容将任务路由到不同图像/视频模型
- GPU 特效引擎与 3D previs、无限画布 moodboard、知识图谱等后期与预演工具
- MCP 工具集使外部 agent 可控制时间线、剪辑、调色、导出并截图自检

## 适用场景

- 用自有 API key 在本机完成从剧本到成片的 AI 视频制作
- 完全离线时用本地开源权重模型跑文生图、生视频和文本步骤
- 让 Claude Code 或 Codex 通过 MCP 自动执行剪辑与生成操作

## 场景标签

`图像生成` `视频生成` `知识图谱` · 领域:内容生成

## 证据(README 行号)

> L3:  An open-source, local-first film studio for AI video: script → director → storyboard → filming → edit → color → exp
> L18: Most AI video tools are a prompt box behind a paywall. This is a **production
> L19: workstation**: a macOS-style desktop app (Electron + React) where the script,

## 星数曲线

```mermaid
xychart-beta
    title "LudwigKienle/ai-video-production-editor 星数(近 22 点)"
    x-axis ["2026-11-07", "2026-11-08", "2026-11-10", "2026-11-11", "2026-11-12", "2026-11-13", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-27", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07"]
    y-axis "stars" 136 --> 212
    line [142, 170, 174, 177, 178, 181, 183, 184, 185, 189, 190, 192, 194, 195, 197, 198, 199, 200, 203, 204, 205, 206]
```

2026-11-07 142 → 2026-12-07 206（+64）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-06 · 置信度 low · 依据 README sha `ab1655dc1f0d` · [字段定义](../../DATASET.md)*
