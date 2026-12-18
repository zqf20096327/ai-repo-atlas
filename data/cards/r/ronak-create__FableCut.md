# ronak-create/FableCut

⭐ 856 · JavaScript · MIT · 推送 2026-12-12 · [GitHub](https://github.com/ronak-create/FableCut) · [官网](fablecut.space) · 个人维护

**浏览器内视频编辑器，AI agent 可通过 MCP/REST 驱动剪辑**

FableCut 是运行在浏览器中的非线性视频编辑器，将整个时间线表示为一个 project.json 文档，任何能写 JSON 的进程都可编辑视频，UI 通过 server-sent events 热更新。人机可同时编辑同一时间线，变更按属性合并、各自拥有独立撤销步骤，并提供 Versions 版本快照。零 npm 依赖，node server.js 即可运行。编辑功能覆盖轨道/片段管理、混音与音频效果、降噪、转场、标记、字幕、转录、媒体管理、多序列与移动端适配；agent 侧提供 fablecut_* 系列 MCP 工具。导出与降噪依赖 ffmpeg。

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

- project.json 即接口：时间线整体暴露为 JSON 文档，MCP + REST 驱动
- 人机协同编辑：按属性合并变更，agent 变更独立成撤销步骤
- 内置 Whisper 转录与文本化剪辑（音频不出本机）
- 降噪、Reframe、Highlights、Clips 等 agent 可调用功能

## 适用场景

- 让 Claude 等 agent 代剪视频，自己在 UI 上实时查看与接管
- 播客/访谈转文字后按文本选词删除剪辑
- 长视频一键切成竖屏短视频用于 TikTok/Shorts/Reels
- 浏览器中完成混音、字幕、导出的完整剪辑流程

## 场景标签

`图像视频处理` `语音识别` · 领域:感知与多模态

## 证据(README 行号)

> L20: FableCut is a Premiere-style non-linear video editor that runs entirely in your
> L22: from the UI, or let an AI agent (Claude Code, Claude Desktop, or anything that
> L26: Zero npm dependencies. One `node server.js`. That's it.

## 星数曲线

```mermaid
xychart-beta
    title "ronak-create/FableCut 星数(近 21 点)"
    x-axis ["2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-09", "2026-12-10", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18"]
    y-axis "stars" 798 --> 861
    line [803, 804, 805, 804, 807, 812, 821, 824, 829, 833, 837, 838, 841, 843, 844, 847, 849, 852, 853, 854, 856]
```

2026-11-19 803 → 2026-12-18 856（+53）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-14 · 置信度 mid · 依据 README sha `726a919d0135` · [字段定义](../../DATASET.md)*
