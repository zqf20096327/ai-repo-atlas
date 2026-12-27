# m4bwav/sfxwright

⭐ 27 · Python · MIT · 推送 2026-12-26 · [GitHub](https://github.com/m4bwav/sfxwright) · 个人维护

**给 AI 编程 agent 用的音效规划/合成/质检技能库**

sfxwright 是面向 AI 编码 agent 的技能包加一个 Python 标准库脚本，覆盖游戏、影视、视频与应用音效的规划、生成、编辑、测量检查与文档记录。核心机制：sounds.json 声音清单驱动流程；sfx.py synth/patch 以程序化配方无模型渲染音效；可选接入用户自有 ComfyUI 服务器运行 Stable Audio 系列模型；check/set/timing/compare 等命令做裁剪、削波、循环接缝等测量检查；每个文件随附模型、提示词、种子、许可证等溯源信息，无衍生许可来源拒绝编辑、未知许可阻止商用发布。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- sfx.py synth/patch 程序化合成音效，无需模型、下载与 GPU
- 可选接入用户自有 ComfyUI 运行 Stable Audio 3 / Stable Audio Open
- check/set/timing/compare/ship 等测量检查命令与发布判定
- 逐文件溯源（模型、提示词、种子、许可、处理步骤）随编辑保留

## 适用场景

- 为游戏事件清单批量规划并生成带变体的音效
- 检查音效文件是否有削波、断点、循环咔哒等问题
- 记录每个音效文件的来源与许可以备商用发布
- 无模型环境下程序化渲染脚步、爆炸、UI 提示音

## 场景标签

 · 领域:游戏/影视音频工具

## 证据(README 行号)

> L7: AI sound effects tend to fail in the same ways: a 3 second request returns 1.6 seconds and silence, one footstep get
> L51: - **Your ComfyUI, if you have one** (how to install). `sfx.py gen` reads what a server offers and runs Stable Audio

## 星数曲线

```mermaid
xychart-beta
    title "m4bwav/sfxwright 星数(近 15 点)"
    x-axis ["2026-12-05", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-22", "2026-12-25", "2026-12-26", "2026-12-27"]
    y-axis "stars" 4 --> 29
    line [6, 7, 8, 13, 14, 16, 17, 18, 19, 21, 22, 24, 25, 26, 27]
```

2026-12-05 6 → 2026-12-27 27（+21）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-21 · 置信度 high · 依据 README sha `03c85a623ee8` · [字段定义](../../DATASET.md)*
