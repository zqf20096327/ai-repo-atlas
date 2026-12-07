# ronak-create/FableCut

⭐ 844 · JavaScript · MIT · 推送 2026-12-06 · [GitHub](https://github.com/ronak-create/FableCut) · [官网](fablecut.space) · 个人维护 · 中文 README

**浏览器内视频剪辑器，可被 AI agent 经 JSON/MCP/REST 驱动**

运行在浏览器中的非线性的、Premiere 风格视频编辑器，把整个时间线暴露为一个 project.json 文档：媒体、片段、轨道、特效、关键帧与转场均可编辑，浏览器 UI 通过 server-sent events 约 150 ms 热重载。零 npm 依赖，一条 node server.js 启动。AI agent（Claude Code、Claude Desktop 或任何支持 MCP/REST 的程序）可通过工具修改时间线，agent 的每次编辑是独立的撤销步骤，并提供 Versions 版本回滚。功能含多轨剪辑、音频混音/降噪、转写（本地 Whisper）、字幕、Reframe、静音删除、节拍对齐等。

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

- 整个项目文件为 JSON 文档，agent 与人可同时编辑同一时间线
- 提供 MCP 工具（fablecut_patch_project、fablecut_auto_duck、fablecut_transcribe 等）
- 浏览器内 Whisper 转写与文本化剪辑，音频不出本机
- agent 编辑独立撤销 + Versions 自动版本回滚

## 适用场景

- 让 AI agent 按指令剪辑视频，人在浏览器里实时查看并撤销
- 把长播客/访谈一键切成竖屏短视频与字幕
- 浏览器内完成混音、降噪、转写等多轨剪辑工作

## 场景标签

 · 领域:视频/创作工具

## 证据(README 行号)

> L3: **A browser video editor that AI agents can drive.**
> L20: FableCut is a Premiere-style non-linear video editor that runs entirely in your
> L32: Most "AI video" tools hide the edit behind an API. FableCut flips that: the

## 星数曲线

```mermaid
xychart-beta
    title "ronak-create/FableCut 星数(近 26 点)"
    x-axis ["2026-11-07", "2026-11-08", "2026-11-10", "2026-11-11", "2026-11-12", "2026-11-13", "2026-11-14", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07"]
    y-axis "stars" 737 --> 853
    line [746, 786, 789, 790, 791, 793, 795, 797, 799, 800, 803, 804, 805, 804, 807, 812, 821, 824, 829, 833, 837, 838, 841, 843, 844, 844]
```

2026-11-07 746 → 2026-12-07 844（+98）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-04 · 置信度 mid · 依据 README sha `12485fac8a93` · [字段定义](../../DATASET.md)*
