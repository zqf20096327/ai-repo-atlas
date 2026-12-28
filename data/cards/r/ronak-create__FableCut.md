# ronak-create/FableCut

⭐ 875 · JavaScript · MIT · 推送 2026-12-26 · [GitHub](https://github.com/ronak-create/FableCut) · [官网](fablecut.space) · 个人维护

**浏览器内视频编辑器：时间线暴露为 JSON，可由 AI agent 驱动**

在浏览器中运行的 Premiere 风格非线性视频编辑器，整个时间线暴露为一个 project.json 文档，可手动编辑、经 UI 编辑或由 MCP/REST 驱动的 AI agent 编辑，UI 通过 server-sent events 热重载并支持人机同时编辑与属性级合并、独立撤销与版本快照。编辑功能覆盖多轨剪切、音频混音/降噪/自动闪避、转写与文字剪辑、字幕、静音移除、节拍对齐与 9:16 重构图等。零 npm 依赖，`node server.js` 即可启动。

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

- 时间线整体暴露为 JSON 文档，AI agent 经 MCP/REST 直接剪辑
- 人机并发编辑：属性级合并、agent 变更独立 Ctrl+Z 撤销、版本快照
- 浏览器内 Whisper 转写与文字级剪辑，音频不出本机
- 零 npm 依赖，单条 node server.js 启动

## 适用场景

- 让 Claude 等 agent 帮我剪视频，同时在 UI 里实时观看和微调
- 把长播客/访谈一键切成 9:16 短视频并生成字幕
- 基于转写文本按台词删除片段
- 为素材自动消除静音、按音乐节拍对齐剪辑点

## 场景标签

`视频生成` · 领域:内容生成

## 证据(README 行号)

> L3: **A browser video editor that AI agents can drive.**
> L22: FableCut is a Premiere-style non-linear video editor that runs entirely in your
> L24: from the UI, or let an AI agent (Claude Code, Claude Desktop, or anything that

## 星数曲线

```mermaid
xychart-beta
    title "ronak-create/FableCut 星数(近 20 点)"
    x-axis ["2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-09", "2026-12-10", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-28"]
    y-axis "stars" 825 --> 879
    line [829, 833, 837, 838, 841, 843, 844, 847, 849, 852, 853, 854, 856, 861, 864, 866, 867, 870, 872, 875]
```

2026-11-29 829 → 2026-12-28 875（+46）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 mid · 依据 README sha `281d417462c2` · [字段定义](../../DATASET.md)*
