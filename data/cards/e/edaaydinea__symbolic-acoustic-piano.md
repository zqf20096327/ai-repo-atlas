# edaaydinea/symbolic-acoustic-piano

⭐ 4 · Python · MIT · 推送 2026-12-11 · [GitHub](https://github.com/edaaydinea/symbolic-acoustic-piano) · [官网](https://edaaydinea.com/portfolio/symbolic-to-acoustic-piano-studio/) · 个人维护

**符号域钢琴 AI 工作室：人性化/作曲/重合成三种模式**

将神经符号智能与确定性声学合成解耦的钢琴生成工作室：模式 A 用双向 Transformer 编码器把机械 MIDI 转为带力度与踏板的表现性演奏；模式 B 用 RoPE 因果 Transformer（MAESTRO 预训练、EMOPIA 微调）以 4 个控制 token 生成 2.5–3 分钟零种子作品；模式 C 通过 AMT 转录将 AI 钢琴 MP3 重合成为无伪影录音室母带。神经输出统一送入 Yamaha C5 采样引擎与双频段音乐厅卷积 DSP 母带处理，输出 24-bit/48kHz WAV。需自行放置 sf2 音色与 MAESTRO/EMOPIA 数据集，提供 CLI 与 Docker 流程。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 三种模式：humanize / compose-v3 / resynthesize 统一 CLI
- RoPE + 周期性 MOOD/SECTION/DENSITY 控制 token 的零种子作曲
- 数据集组成级泄漏修复与 pytest 自动化验证
- Yamaha C5 音源 + 纯 DSP 音乐厅卷积母带（-1.0 dBFS）

## 适用场景

- 把量化网格上的机械 MIDI 转成有力度和踏板的演奏
- 按情绪/段落/密度 token 生成 2.5–3 分钟钢琴作品
- 把 AI 生成的钢琴 MP3 重合成为录音室级母带

## 场景标签

 · 领域:音乐/音频 AI

## 证据(README 行号)

> L5: End-to-end neural audio generators often suffer from phase artifacts, spectral smearing, and zero note-level editabi
> L56: Evolved across three iterations (`v1 -> v2 -> v3`) from an absolute-positional MAESTRO model to a **RoPE Causal Tra
> L145: # Mode A: Humanize a flat MIDI (e.g., Interstellar) and render studio WAV

## 星数曲线

```mermaid
xychart-beta
    title "edaaydinea/symbolic-acoustic-piano 星数(近 3 点)"
    x-axis ["2026-12-14", "2026-12-18", "2026-12-26"]
    y-axis "stars" 2 --> 5
    line [3, 4, 4]
```

2026-12-14 3 → 2026-12-26 4（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-16 · 置信度 high · 依据 README sha `c98c75ae6918` · [字段定义](../../DATASET.md)*
