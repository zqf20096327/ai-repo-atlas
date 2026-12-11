# ronak-create/FableCut

⭐ 849 · JavaScript · MIT · 推送 2026-12-08 · [GitHub](https://github.com/ronak-create/FableCut) · [官网](fablecut.space) · 个人维护 · 中文 README

**浏览器内非线性视频编辑器，AI agent 可通过 JSON 时间线与 MCP/REST 驱动**

在浏览器中运行的 Premiere 风格非线性视频编辑器，整条时间线以一个 project.json 文档表达，涵盖媒体、片段、轨道、特效、关键帧与转场；任何能写 JSON 的进程（Claude Code、Claude Desktop 或任何支持 MCP/REST 的 agent）都可编辑视频，浏览器 UI 通过 server-sent events 约 150ms 热更新，人与 agent 可同时编辑并按属性合并变更。Agent 的改动是独立撤销步骤，并自动保留 Versions 快照。零 npm 依赖，node server.js 一条命令运行。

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

- project.json 即接口：媒体/片段/轨道/特效/关键帧/转场全部可由 JSON 编辑
- MCP + REST 双通道供 agent 驱动，UI 实时热更新，人机并行编辑与属性级合并
- agent 改动独立撤销（Ctrl+Z 先回退 agent 步骤），自动保留 Versions 快照
- 内置 Whisper 浏览器内转录与文本化剪辑、字幕生成、响度归一化、静音移除、节拍吸附

## 适用场景

- 让 Claude 等 agent 自动完成粗剪、切静音、对节拍、生成竖版短视频
- 播客/访谈长视频一键切成多段带字幕的 9:16 短片段
- 浏览器与移动端触屏上完成多轨视频剪辑与混音导出

## 场景标签

`图像视频处理` · 领域:感知与多模态

## 证据(README 行号)

> L20: FableCut is a Premiere-style non-linear video editor that runs entirely in your
> L23: speaks MCP/REST) cut your video for you while you watch the timeline update
> L26: Zero npm dependencies. One `node server.js`. That's it.

## 星数曲线

```mermaid
xychart-beta
    title "ronak-create/FableCut 星数(近 24 点)"
    x-axis ["2026-11-12", "2026-11-13", "2026-11-14", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-09", "2026-12-10", "2026-12-11"]
    y-axis "stars" 786 --> 854
    line [791, 793, 795, 797, 799, 800, 803, 804, 805, 804, 807, 812, 821, 824, 829, 833, 837, 838, 841, 843, 844, 847, 849, 849]
```

2026-11-12 791 → 2026-12-11 849（+58）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-11 · 置信度 mid · 依据 README sha `393ae32bfefd` · [字段定义](../../DATASET.md)*
