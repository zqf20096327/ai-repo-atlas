# metiutek/editormusic-ai

⭐ 5 · Python · MIT · 推送 2026-12-29 · [GitHub](https://github.com/metiutek/editormusic-ai) · [官网](https://metiutek.github.io/editormusic-ai/) · 个人维护

**AI 代理可操控的开源 DAW，用自然语言作曲混音**

medit 是一个在浏览器中运行的开源 DAW，提供编排、钢琴卷帘、混音器与 31 种效果；同时通过 MCP 暴露约 100 个工具，让 Claude Code、Cursor 等 AI 代理执行作曲、编曲、混音、母带（-14 LUFS）等操作，鼠标与代理调用同一套操作。内置合成器、自动调音、人声录制、stem 分离与可选的本地/云端生成模型（ACE-Step、Stable Audio、RVC/Demucs）。MIT 许可，本地运行，支持 Windows/macOS/Linux，Python 3.10+，无需 GPU（生成模型可选 GPU）。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 通过 MCP 提供约 100 个工具，AI 代理可在 DAW 中作曲、混音、导出
- 生成结果保持可编辑：音符、和弦、轨道均可手动修改并可撤销
- 本地/云端生成能力：整曲生成（ACE-Step）、文生唱、loops（Stable Audio）、stem 分离（UVR/Demucs）
- 代理通过 LUFS、频谱、钢琴卷帘图像等测量数据'听取'混音

## 适用场景

- 用自然语言让 AI 代理写一首带和弦、鼓、贝斯、人声的歌并做母带
- 在 DAW 中手动调整 AI 生成的每个音符与效果
- 分离人声并用自定义 RVC 声音模型重新演唱
- 录制麦克风人声并自动对齐节拍与调音

## 场景标签

 · 领域:音乐/音频创作工具

## 证据(README 行号)

> L7:  mixing and mastering to -14 LUFS. Works with Claude Code, Cursor, Codex and any MCP client.
> L33: the buttons, the built-in assistant and any MCP agent call the exact same operations.
> L40: - 🤖 **Generative AI, local or cloud** — text to music (whole sung songs, ACE-Step), text to sing (a voice sung over

## 星数曲线

```mermaid
xychart-beta
    title "metiutek/editormusic-ai 星数(近 3 点)"
    x-axis ["2026-12-27", "2027-01-01", "2027-01-02"]
    y-axis "stars" 2 --> 6
    line [3, 5, 5]
```

2026-12-27 3 → 2027-01-02 5（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 high · 依据 README sha `1cbfab9d7f7e` · [字段定义](../../DATASET.md)*
