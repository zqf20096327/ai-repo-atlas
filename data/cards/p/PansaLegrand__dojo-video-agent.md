# PansaLegrand/dojo-video-agent

⭐ 160 · TypeScript · MIT · 推送 2026-12-13 · [GitHub](https://github.com/PansaLegrand/dojo-video-agent) · [官网](https://github.com/PansaLegrand/dojo-video-engine) · 个人维护

**本地运行的开源视频编辑器，AI 代理与你共享同一时间线**

以 localhost 单用户应用运行的视频编辑器：导入素材后可手动编辑，也可通过聊天让 AI 代理修改时间线，经校验的聊天编辑直接生效，提供 Compare 与 Undo 审查和撤销。手动编辑、字幕导入、预览与 MP4 导出在浏览器内完成且无需 API key；聊天编辑与语音识别需在 Provider settings 配置自有 key。使用 TypeScript 编写，MIT 许可，可通过扩展添加代理工具。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- AI 代理与用户在同一时间线上协作编辑，Compare/Undo 支持审查与回滚
- 手动编辑、预览与 MP4 导出完全在浏览器内完成，无需 API key
- 可选 ElevenLabs 配音与 Kie 音乐适配器，使用用户自有账户
- 通过 node 脚本导入可编辑示例项目，无需 API key 即可渲染

## 适用场景

- 本地剪辑素材并导出 MP4，不上传云端
- 通过对话修改标题、字幕、转场等时间线元素
- 导入语音片段生成并翻译字幕
- 研究并扩展 TypeScript 视频代理工具

## 场景标签

`图像视频处理` `语音识别` · 领域:感知与多模态

## 证据(README 行号)

> L6: **An open-source video editor where you and an AI agent work on the same timeline.** Run locally, bring your own mod
> L108: Dojo Video Agent includes the shared editor UI, command validation, timeline history, captions, editable graphics,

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
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 high · 依据 README sha `339bbdbc5842` · [字段定义](../../DATASET.md)*
