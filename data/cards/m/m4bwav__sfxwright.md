# m4bwav/sfxwright

⭐ 22 · Python · MIT · 推送 2026-12-19 · [GitHub](https://github.com/m4bwav/sfxwright) · 个人维护

**游戏/影视音效生产技能：AI agent 规划、合成、检测并记录来源**

sfxwright 是面向 AI 编码 agent 的技能包加一个 Python 标准库脚本，覆盖音效从规划到交付的流程：brief/shot list 生成 sounds.json 排期文件；无模型路径用程序化配方合成脚步、UI 点击、爆炸等；有 ComfyUI 服务器时调用 Stable Audio 系模型生成；提供剪辑、循环、序列编辑与基于测量的检查（削波、循环接缝、近似重复等）、逐文件来源与许可追踪（模型/提示词/种子/许可随文件保存），并输出 cue sheet 等文档。依赖 Python 3.9，ffmpeg 可选。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 程序化合成路径无需模型、GPU 或下载
- 通过本地 ComfyUI 服务器运行 Stable Audio 3 / Stable Audio Open
- 基于测量的检查命令（削波、循环接缝、近似重复、音画同步等）
- 逐文件来源追踪：模型、提示词、种子、许可与处理步骤随文件保存

## 适用场景

- 为游戏事件列表批量生成并管理音效变体
- 交付前用测量检查与 ship 判定把关音效可用性
- 追踪每个音频文件的模型来源与许可以确认可发布

## 场景标签

 · 领域:游戏/影视音频工具

## 证据(README 行号)

> L7: AI sound effects tend to fail in the same ways: a 3 second request returns 1.6 seconds and silence, one footstep get
> L12: - **Sounds with no model.** `sfx.py synth` renders footsteps, struck objects, UI clicks, wind, fire, explosions, gu
> L13: - **Your ComfyUI, if you have one.** `sfx.py gen` reads what a server offers and runs Stable Audio 3 or Stable Audi

## 星数曲线

```mermaid
xychart-beta
    title "m4bwav/sfxwright 星数(近 12 点)"
    x-axis ["2026-12-05", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-20"]
    y-axis "stars" 5 --> 23
    line [6, 7, 8, 13, 14, 16, 17, 18, 19, 21, 22, 22]
```

2026-12-05 6 → 2026-12-20 22（+16）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-05 · 置信度 high · 依据 README sha `7295b8ed7488` · [字段定义](../../DATASET.md)*
