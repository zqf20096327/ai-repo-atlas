# PansaLegrand/dojo-video-agent

⭐ 150 · TypeScript · MIT · 推送 2026-12-03 · [GitHub](https://github.com/PansaLegrand/dojo-video-agent) · [官网](https://github.com/PansaLegrand/dojo-video-engine) · 个人维护

**本地运行的开源视频编辑器，可与 AI 代理在同一时间线协作剪辑**

基于 TypeScript 的单用户本地视频编辑器：导入素材后在时间线上手动剪辑或通过对话让 AI 代理生成修改，经命令验证后直接应用，提供 Compare 与 Undo 检查或撤销编辑，浏览器内完成预览与 MP4 导出。手动剪辑、字幕导入、预览与导出无需 API key；对话编辑、语音转录、音乐生成为可选 BYOK 配置。通过 git clone 与 npm 脚本启动本地服务，要求 Node 20.19+ 与支持 WebCodecs 的浏览器。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- AI 代理与用户在同一时间线协作，对话修改经验证后直接应用，带 Compare/Undo
- 手动剪辑、字幕导入、预览与 MP4 导出无需任何 API key
- BYOK 模式：自行配置 GPT Responses API、ASR 与音乐生成密钥
- 时间线历史、字幕、可编辑图形、浏览器预览与导出内置

## 适用场景

- 在本地剪辑素材并导出 MP4，不上传到云端
- 通过对话增改标题、字幕与片头片尾
- 为语音片段生成并翻译字幕
- 研究或扩展视频编辑代理的工具与技能

## 场景标签

`视频生成` · 领域:内容生成

## 证据(README 行号)

> L6: **An open-source video editor where you and an AI agent work on the same timeline.** Run locally, bring your own mod
> L95: Dojo Video Agent includes the shared editor UI, command validation, timeline history, captions, editable graphics, 
> L111: Create a project and import a short clip. **Manual editing, subtitle import, preview, and MP4 export need no API k

## 星数曲线

```mermaid
xychart-beta
    title "PansaLegrand/dojo-video-agent 星数(近 17 点)"
    x-axis ["2026-11-16", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05"]
    y-axis "stars" 47 --> 159
    line [56, 59, 62, 65, 67, 73, 75, 81, 96, 100, 110, 115, 118, 127, 136, 144, 150]
```

2026-11-16 56 → 2026-12-05 150（+94）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-28 · 置信度 high · 依据 README sha `04ef9220e974` · [字段定义](../../DATASET.md)*
