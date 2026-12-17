# PansaLegrand/dojo-video-agent

⭐ 160 · TypeScript · MIT · 推送 2026-12-13 · [GitHub](https://github.com/PansaLegrand/dojo-video-agent) · [官网](https://github.com/PansaLegrand/dojo-video-engine) · 个人维护

**本地运行的 AI 代理视频剪辑器：聊天与手动共编辑时间线**

开源视频编辑器，用户与 AI 代理在同一时间线协作：导入素材后可手动剪辑，也可通过聊天让代理修改标题、字幕、转场等，普通编辑直接应用并提供 Compare 与 Undo。渲染与 MP4 导出在浏览器内完成，手动剪辑、字幕导入与导出无需 API key；聊天编辑与语音识别需自行配置 provider key。以 Node 驱动的本地单用户应用运行，需 Node 20.19+ 与支持 WebCodecs 的浏览器。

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

- 聊天指令驱动的时间线编辑，带 Compare 与 Undo 回溯
- 手动剪辑、预览与 MP4 导出无需 API key
- 浏览器内渲染导出，支持 WebCodecs 的 Chromium 为测试路径
- Windows（含 Win11）/PowerShell、macOS、Linux 均支持启动

## 适用场景

- 导入素材在时间线上手动剪辑并导出 MP4
- 通过对话修改标题、加字幕并翻译
- 给素材加 3D 倒计时片头或致谢片尾

## 场景标签

`图像视频处理` · 领域:感知与多模态

## 证据(README 行号)

> L6: **An open-source video editor where you and an AI agent work on the same timeline.** Run locally, bring your own mod
> L111: Create a project and import a short clip. **Manual editing, subtitle import, preview, and MP4 export need no API k
> L95: Dojo Video Agent includes the shared editor UI, command validation, timeline history, captions, editable graphics, 

## 星数曲线

```mermaid
xychart-beta
    title "PansaLegrand/dojo-video-agent 星数(近 23 点)"
    x-axis ["2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-13", "2026-12-16", "2026-12-17"]
    y-axis "stars" 48 --> 189
    line [59, 62, 65, 67, 73, 75, 81, 96, 100, 110, 115, 118, 127, 136, 144, 150, 159, 166, 171, 177, 178, 160, 160]
```

2026-11-18 59 → 2026-12-17 160（+101）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-05 · 置信度 high · 依据 README sha `716d15ca90b9` · [字段定义](../../DATASET.md)*
