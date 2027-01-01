# babureddy-h/ComfyUI-ACE-Music-Workflow

⭐ 6 · Python · MIT · 推送 2026-12-21 · [GitHub](https://github.com/babureddy-h/ComfyUI-ACE-Music-Workflow) · 个人维护

**给 ComfyUI 用户的歌曲工作流：从人声/MIDI 提取乐谱并填词**

一套 ComfyUI 自定义节点包，面向使用 ACE Music V1 Flash 模型的音乐创作流程：从人声录音或 MIDI 文件提取调性、BPM、拍号并生成 ABC 乐谱，做多语言歌词与旋律的动态规划对齐检查，内置可交互的 Score Roll 乐谱编辑器（拖拽音高、时值、休止与拍号重排），支持进程内 48 kHz 流式播放、MP3/WAV/FLAC 保存，并自动输出 0–100 的 Tune Match 保真报告。核心 DSP 与对齐逻辑以 Rust/PyO3 编译为 abi3 扩展，提供一键安装脚本，需 ComfyUI v0.49.0+ 与放置在 models/checkpoints/ 的 ACE Music 检查点文件。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 音频/MIDI 到 ABC 乐谱提取（YIN 音高追踪、Krumhansl-Schmuckler 调性估计）
- 基于动态规划的歌词-旋律对齐检查与逐行不匹配报告
- 内置增强版 Score Roll 编辑器：音高、时值、休止、拍号编辑与框选闭合间隙
- Rust/PyO3 核心 + Python 包装，预编译二进制随安装脚本分发，无需 Rust 编译器

## 适用场景

- 用人声哼唱或 MIDI 文件生成可编辑的乐谱并填入多语言歌词
- 在 ComfyUI 内实时试听并保存 ACE Music 生成的音频
- 渲染前检查歌词音节与旋律音符是否匹配

## 场景标签

 · 领域:音乐/音频生成工具

## 证据(README 行号)

> L1: ComfyUI-ACE-Music-Workflow — 6 steps from vocal or MIDI input to audited song: Input, Extract, Align, Edit, Stream, 
> L7:  A self-contained, Rust-accelerated song workflow for ComfyUI and ACE Music V1 Flash.
> L25:  🎙️ Melody in, not blind prompts Start from a vocal recording or <code>.mid</code> file. The Rust <code>PyO3</code>

## 星数曲线

```mermaid
xychart-beta
    title "babureddy-h/ComfyUI-ACE-Music-Workflow 星数(近 4 点)"
    x-axis ["2026-12-28", "2026-12-30", "2026-12-31", "2027-01-01"]
    y-axis "stars" 2 --> 7
    line [3, 5, 6, 6]
```

2026-12-28 3 → 2027-01-01 6（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 high · 依据 README sha `bf0c9cc3b922` · [字段定义](../../DATASET.md)*
