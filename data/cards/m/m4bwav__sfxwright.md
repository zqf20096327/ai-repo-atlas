# m4bwav/sfxwright

⭐ 22 · Python · MIT · 推送 2026-12-20 · [GitHub](https://github.com/m4bwav/sfxwright) · 个人维护

**给 AI 编码 agent 的游戏音效规划/生成/校验技能**

面向 AI 编码 agent 的技能包加一个 Python 标准库脚本（sfx.py），覆盖游戏、影视与应用音效的规划、生成、编辑、测量校验与文档。核心机制：sfx.py synth/patch 用程序化配方离线渲染脚步、爆炸、火焰等声音，无需模型与下载；有 ComfyUI 服务器时可调用 Stable Audio 3/Open 生成；check/set/timing/compare 等命令做削波、循环接缝、近似重复等测量检查；每个文件随附来源、许可与处理步骤的溯源记录，ND 许可拒绝编辑、未知许可阻断商用。脚本需 Python 3.9+，ffmpeg 为可选扩展。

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

- sfx.py synth/patch 程序化渲染音效，无模型、无下载、无 GPU
- check/set/timing/compare/ship 等测量式校验命令
- 随文件保存的溯源链：模型、提示、种子、许可与每步处理
- 通过 claude plugin marketplace 安装，其他 agent 可直接读 SKILL.md 运行脚本

## 适用场景

- 按 shot list 或游戏事件表批量规划并生成音效
- 校验 AI 生成的音效长度、削波、循环接缝等问题
- 管理音效资产的许可合规与来源记录
- 从 JSON patch 渲染可复现的分层合成音效

## 场景标签

 · 领域:游戏音频/内容生成工具

## 证据(README 行号)

> L7: AI sound effects tend to fail in the same ways: a 3 second request returns 1.6 seconds and silence, one footstep get
> L50: - **Sounds with no model.** `sfx.py synth` renders footsteps, struck objects, UI clicks, wind, fire, explosions, gu
> L51: - **Your ComfyUI, if you have one** (how to install). `sfx.py gen` reads what a server offers and runs Stable Audio

## 星数曲线

```mermaid
xychart-beta
    title "m4bwav/sfxwright 星数(近 12 点)"
    x-axis ["2026-12-05", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-21"]
    y-axis "stars" 5 --> 23
    line [6, 7, 8, 13, 14, 16, 17, 18, 19, 21, 22, 22]
```

2026-12-05 6 → 2026-12-21 22（+16）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-20 · 置信度 high · 依据 README sha `e8b271589ec1` · [字段定义](../../DATASET.md)*
