# m4bwav/sfxwright

⭐ 29 · Python · MIT · 推送 2027-01-01 · [GitHub](https://github.com/m4bwav/sfxwright) · 个人维护

**为游戏/影视产出与审计音效的 AI agent 技能与脚本**

面向 AI 编码 agent 的技能包加一个独立 Python 脚本：从需求清单生成 sounds.json 音效计划，用程序化合成（无需模型、无 GPU）产出脚步、爆炸、火焰等音效，也可连接 ComfyUI 服务器运行 Stable Audio 生成；提供剪辑、循环、脚步序列等脚本编辑，以及测量式检查（削波、剪辑结尾、咔嗒声、变体重复度）和逐文件来源/许可溯源。经 claude plugin marketplace 或 agy 安装，其他 agent 可直接运行脚本。默认参数基于单人盲听小样本，作者声明其检查覆盖有局限。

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

- 程序化合成无需模型、下载与 GPU，带 seed 可复现
- 逐文件溯源：模型、prompt、seed、许可随文件保存，ND 许可拒绝编辑、未知许可阻止商用
- 测量式检查命令集（check/set/timing/compare/avsync/ship）
- 可读取 ComfyUI 服务器运行 Stable Audio 3 / Stable Audio Open

## 适用场景

- 为游戏事件批量规划并生成音效变体
- 发布前检查音效是否可商用并留存来源记录
- 为引擎/Blender 相机轨迹做声景同步与音画对齐

## 场景标签

 · 领域:游戏音频/内容生成工具

## 证据(README 行号)

> L7: AI sound effects tend to fail in the same ways: a 3 second request returns 1.6 seconds and silence, one footstep get
> L50: - **Sounds with no model.** `sfx.py synth` renders footsteps, struck objects, UI clicks, wind, fire, explosions, gu
> L70: - **Provenance that survives edits.** Model, prompt, seed, library, licence and every processing step travel with e

## 星数曲线

```mermaid
xychart-beta
    title "m4bwav/sfxwright 星数(近 17 点)"
    x-axis ["2026-12-05", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-22", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-31", "2027-01-02"]
    y-axis "stars" 4 --> 31
    line [6, 7, 8, 13, 14, 16, 17, 18, 19, 21, 22, 24, 25, 26, 27, 29, 29]
```

2026-12-05 6 → 2027-01-02 29（+23）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-02 · 置信度 high · 依据 README sha `1c456c8bce25` · [字段定义](../../DATASET.md)*
