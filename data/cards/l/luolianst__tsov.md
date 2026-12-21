# luolianst/tsov

⭐ 24 · Python · AGPL-3.0 · 推送 2026-12-09 · [GitHub](https://github.com/luolianst/tsov) · 个人维护 · 中文 README

**本地优先 AI 音乐工作台：哼唱转可编辑乐曲项目**

本地运行于浏览器的音乐工作台，覆盖哼唱录音导入→转录（RMVPE/GAME 等引擎）→编曲→混音→导出 MIDI/母带的完整流程。LLM agent 通过与人类共用的事务化命令层（EditBatch）编辑项目，每步变更可审查、可 diff、可撤销。除 LLM 调用外全部本地运行；大型第三方引擎（FluidSynth、转录模型权重等）不随仓库分发，需自行放置或用脚本拉取。当前为 v0.1 原型，Windows 优先，macOS/Linux 未测试。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `viral` | AGPL-3.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | `idea` | |

## 能力要点

- 人类与 agent 共享同一命令层，所有编辑为可撤销事务
- 哼唱快速通道：降噪→转录→量化→调式吸附，产出可编辑 MIDI
- 浏览器工作台：钢琴卷帘、多轨编配、效果链、自动化、无损剪辑
- fetch_engines.py 一键拉取转录/分离引擎并做功能自检

## 适用场景

- 把哼唱录音转成可继续编辑的多轨 MIDI 项目
- 通过对话让 agent 做编曲、配器与混音指导
- 本地导出母带/分轨/stems/MIDI

## 场景标签

`语音识别` · 领域:感知与多模态

## 证据(README 行号)

> L6: > tsov is a local-first, AI-native music workspace: hum a melody, and an LLM agent works on a real music project *wi
> L28: The whole loop runs **locally** in a browser UI served by `tsov web`. The only cloud piece is the LLM endpoint you 
> L122: - **The agent needs an LLM key.** Everything else runs offline.

## 星数曲线

```mermaid
xychart-beta
    title "luolianst/tsov 星数(近 3 点)"
    x-axis ["2026-11-22", "2026-12-13", "2026-12-21"]
    y-axis "stars" 22 --> 25
    line [23, 24, 24]
```

2026-11-22 23 → 2026-12-21 24（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-20 · 置信度 high · 依据 README sha `8b7ee47e2b7a` · [字段定义](../../DATASET.md)*
