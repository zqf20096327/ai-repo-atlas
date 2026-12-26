# fulln/cinevlog-agent

⭐ 15 · Python · NOASSERTION · 推送 2026-12-16 · [GitHub](https://github.com/fulln/cinevlog-agent) · 个人维护 · 中文 README

**给 vlog 拍摄者的全自动视频剪辑工具，可作 AI 编程助手技能**

用代码自动剪辑 Vlog 的命令行工具：自动挑选稳定镜头、OpenCV 防抖、生成双语动态字幕与杂志风/三宫格封面、按音乐鼓点卡点并对齐旁白时长。提供全自动盲剪与网页工作台（cinevlog studio）两种流程，并附 SKILL.md 供 Claude Code/Antigravity/Cursor 作为技能调用。纯音乐卡点模式无需任何模型或 API Key；AI 字幕与旁白需配置云 API 或本地模型。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | NOASSERTION |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 自动挑镜头 + OpenCV 平滑防抖 + 鼓点卡点剪辑
- broll 模式无需 AI 模型与 API Key 即可出片
- 网页工作台支持浏览原片、勾选片段、写备注
- SKILL.md 可作为 Claude Code/Antigravity/Cursor 技能插件

## 适用场景

- 把旅行拍的几十段素材一键剪成卡点成片
- 在网页里挑完镜头写好备注后自动精剪
- 在 Claude Code 里用大白话吩咐 AI 剪片

## 场景标签

`图像视频处理` · 领域:感知与多模态

## 证据(README 行号)

> L18: **CineVlog-Agent** 就是一个用代码全自动剪 Vlog 的工具（也可以作为 Claude Code / Antigravity / Cursor 的技能插件）：
> L58: #### A. 最简单：纯音乐卡点大片（不用装任何 AI 大模型、也不用填任何 API Key）
> L116: > **先看这句**：如果你只是跑 `--mode broll` 纯音乐卡点剪辑，**下面全都可以不装、不配！**

## 星数曲线

```mermaid
xychart-beta
    title "fulln/cinevlog-agent 星数(近 6 点)"
    x-axis ["2026-12-13", "2026-12-15", "2026-12-19", "2026-12-23", "2026-12-25", "2026-12-26"]
    y-axis "stars" 9 --> 16
    line [10, 12, 13, 14, 15, 15]
```

2026-12-13 10 → 2026-12-26 15（+5）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-12 · 置信度 mid · 依据 README sha `63b81e539744` · [字段定义](../../DATASET.md)*
