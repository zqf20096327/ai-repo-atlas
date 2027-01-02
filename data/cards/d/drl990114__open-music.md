# drl990114/open-music

⭐ 16 · TypeScript · Apache-2.0 · 推送 2026-12-28 · [GitHub](https://github.com/drl990114/open-music) · [官网](https://www.open-music.art/) · 个人维护

**本地优先多轨乐谱与吉他谱创作应用，支持 AI 作曲**

面向 macOS/Windows/Linux 的本地优先音乐工作区，用于多轨乐谱与吉他谱创作。核心机制：通过用户自选的模型服务（本地或云 API）生成或修订选中小节的乐谱；乐谱、对话与版本历史均保存在本地设备。支持 Guitar Pro 导入导出、MIDI/WAV 导出、慢速播放与循环练习；连接自建 YuE2 服务可将歌词转为带人声与伴奏的歌曲。提供 CLI 与 agent 技能，供外部 agent 调用作曲、修订、导出等功能。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 多轨乐谱创作与逐小节修订，修订前可预览对比
- Guitar Pro 导入导出，MIDI/WAV 导出
- 练习功能：分轨混音、慢速播放、选段循环与节拍器
- 包含 openmusic CLI 与可安装的 agent 技能

## 适用场景

- 用本地模型生成和修订多轨乐谱
- 导入 Guitar Pro 文件并导出 MIDI/WAV
- 慢速循环练习选段
- 让 AI agent 代为执行作曲与导出操作

## 场景标签

 · 领域:音乐创作/桌面工具

## 证据(README 行号)

> L11: - **Play and practice.** Mix individual tracks, slow down playback, and loop selected bars with a metronome and cou
> L13: - **Turn lyrics into songs.** Connect your own YuE2-Turbo service to generate vocals and accompaniment. Takes with 

## 星数曲线

```mermaid
xychart-beta
    title "drl990114/open-music 星数(近 5 点)"
    x-axis ["2026-12-25", "2026-12-26", "2026-12-27", "2026-12-28", "2027-01-02"]
    y-axis "stars" 3 --> 17
    line [4, 8, 11, 16, 16]
```

2026-12-25 4 → 2027-01-02 16（+12）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-24 · 置信度 high · 依据 README sha `a007376c47c3` · [字段定义](../../DATASET.md)*
