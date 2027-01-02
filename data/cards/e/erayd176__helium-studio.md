# erayd176/helium-studio

⭐ 15 · Python · MIT · 推送 2026-12-23 · [GitHub](https://github.com/erayd176/helium-studio) · 个人维护

**对话式循环音乐工作室：说/哼/唱即可改变循环**

本地运行的实时音乐工作室（自称"隐形 DAW"）：循环播放中按住按键说话、哼唱、beatbox 或演唱，改动在下一小节生效。语言模型（Gemini）通过工具调用决定改什么，音频由本机 Python 实时引擎渲染；含 475 种音色、场景切换、MIDI 控制、整套录制与 WAV/stems/MIDI 导出。无 API key 时除对话外的功能仍可用。提供 Windows/Mac 安装包与 Linux 源码运行，标注为进行中的作品，Windows/Mac 未在真机实测。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 语音/哼唱/beatbox/演唱输入，哼唱本地转音符无需 key
- LLM 工具调用 + 本机 Python 实时音频引擎，改动对齐小节线
- 475 音色 15 族、88 演奏风格、8 场景与整套 24-bit WAV 录制
- 导出 mix/stems/MIDI，虚拟 MIDI 口供其他 DAW 同录

## 适用场景

- 不动 DAW 界面，用语言描述生成和修改循环
- 即兴哼唱旋律直接变成循环节拍轨
- 现场演出用场景切换与 build-up 录整套 set

## 场景标签

`语音 Agent` · 领域:对话与助手

## 证据(README 行号)

> L42: A language model (Gemini Helium) decides *what* to change. Everything you hear is rendered
> L94: **Without a key**, everything except the model works: starter grooves, the sound library, the

## 星数曲线

```mermaid
xychart-beta
    title "erayd176/helium-studio 星数(近 5 点)"
    x-axis ["2026-12-24", "2026-12-25", "2026-12-30", "2026-12-31", "2027-01-02"]
    y-axis "stars" 13 --> 17
    line [14, 15, 16, 15, 15]
```

2026-12-24 14 → 2027-01-02 15（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-24 · 置信度 high · 依据 README sha `02ef26580a59` · [字段定义](../../DATASET.md)*
