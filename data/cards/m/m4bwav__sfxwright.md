# m4bwav/sfxwright

⭐ 29 · Python · MIT · 推送 2026-12-30 · [GitHub](https://github.com/m4bwav/sfxwright) · 个人维护

**给 AI 编码代理做游戏/影视音效的技能包与脚本**

sfxwright 是面向 AI 编码代理的技能（Claude Code 插件形式安装）加一个标准库 Python 脚本，用于音效的规划、生成、编辑、检测与文档化。生成路径有两条：sfx.py synth/patch 用程序化配方渲染脚步、火焰、爆炸等，无模型、无下载；已有 ComfyUI 服务器的可经 sfx.py gen 运行 Stable Audio 系列模型。检测命令按测量报告削波、循环接缝、近重复等，并为每个文件保留模型、prompt、seed 与许可的溯源记录；未知名许可会阻断商业项目，拒绝复刻知名音效。脚本仅需 Python 3.9+；ffmpeg 为可选依赖。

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

- 程序化配方合成音效，无模型、无下载、无 GPU
- 可选接入自有 ComfyUI 运行 Stable Audio 3 / Open
- 按测量执行的检测命令（check/set/timing/compare）与 ship 出厂判定
- 每文件溯源：模型、prompt、seed、许可随文件保留并跨编辑存活

## 适用场景

- 为游戏事件批量规划并生成脚步、UI 音、爆炸等音效
- 上线前按测量检查削波、循环接缝与变体重复度
- 记录每个音效文件的来源与许可以便合规交付

## 场景标签

 · 领域:游戏/媒体音频工具

## 证据(README 行号)

> L7: AI sound effects tend to fail in the same ways: a 3 second request returns 1.6 seconds and silence, one footstep get
> L50: - **Sounds with no model.** `sfx.py synth` renders footsteps, struck objects, UI clicks, wind, fire, explosions, gu

## 星数曲线

```mermaid
xychart-beta
    title "m4bwav/sfxwright 星数(近 17 点)"
    x-axis ["2026-12-05", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-22", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-31", "2027-01-01"]
    y-axis "stars" 4 --> 31
    line [6, 7, 8, 13, 14, 16, 17, 18, 19, 21, 22, 24, 25, 26, 27, 29, 29]
```

2026-12-05 6 → 2027-01-01 29（+23）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 high · 依据 README sha `b4ed5b1f13f6` · [字段定义](../../DATASET.md)*
