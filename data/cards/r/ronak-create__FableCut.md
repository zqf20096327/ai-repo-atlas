# ronak-create/FableCut

⭐ 841 · JavaScript · MIT · 推送 2026-12-03 · [GitHub](https://github.com/ronak-create/FableCut) · [官网](fablecut.space) · 个人维护

**AI agent 可驱动的浏览器视频编辑器，时间线即 JSON**

在浏览器中运行的 Premiere 风格非线性视频编辑器，把整个时间线暴露为一份 project.json，可通过 UI、手写 JSON 或 MCP/REST 由 AI agent 编辑，界面通过 server-sent events 实时热刷新，人与 agent 可同时编辑同一时间线；agent 的每次修改独立成撤销步骤，并有 Versions 版本历史与强制确认机制。功能覆盖轨道管理、混音与 LUFS、转场、字幕、转录（浏览器内 Whisper）、降噪、节拍对齐等。零 npm 依赖，一条 node server.js 启动。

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

- project.json 作为接口，任何能写 JSON 的进程都可编辑视频
- MCP + REST 双协议供 Claude Code/Claude Desktop 等 agent 驱动
- agent 编辑独立撤销步骤与自动版本保存机制
- 浏览器内 Whisper 转录，音频不离开本机

## 适用场景

- 让 agent 从长视频自动剪出短视频片段
- 人机协同剪辑，同一时间线实时协作
- 基于转录文本删词剪口播内容
- 播客清理、对齐节拍剪辑等重复流程固化

## 场景标签

`图像视频处理` · 领域:感知与多模态

## 证据(README 行号)

> L20: FableCut is a Premiere-style non-linear video editor that runs entirely in your
> L22: from the UI, or let an AI agent (Claude Code, Claude Desktop, or anything that
> L26: Zero npm dependencies. One `node server.js`. That's it.

## 星数曲线

```mermaid
xychart-beta
    title "ronak-create/FableCut 星数(近 25 点)"
    x-axis ["2026-11-01", "2026-11-02", "2026-11-06", "2026-11-08", "2026-11-10", "2026-11-11", "2026-11-12", "2026-11-13", "2026-11-14", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04"]
    y-axis "stars" 737 --> 850
    line [772, 774, 746, 786, 789, 790, 791, 793, 795, 797, 799, 800, 803, 804, 805, 804, 807, 812, 821, 824, 829, 833, 837, 838, 841]
```

2026-11-01 772 → 2026-12-04 841（+69）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-02 · 置信度 mid · 依据 README sha `d1b0b9fcaa7a` · [字段定义](../../DATASET.md)*
