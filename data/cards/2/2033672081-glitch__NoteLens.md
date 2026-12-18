# 2033672081-glitch/NoteLens

⭐ 64 · Python · AGPL-3.0 · 推送 2026-12-09 · [GitHub](https://github.com/2033672081-glitch/NoteLens) · 个人维护 · 中文 README

**乐谱图片转可编辑 MusicXML/MIDI 的桌面 OMR 工作台**

桌面端光学乐谱识别（OMR）工作台，将乐谱 PDF 与图像（最长 64 页管弦乐总谱）转为可编辑的 MusicXML 4.0 与 MIDI。机制为本地确定性几何引擎（谱表跟踪、小节线切片、拍数守恒校验、DTD 校验）配合多模态视觉模型读取页面切片，用户自备 VLM API 或委托桌面 AI Agent。保留连奏、力度、歌词等音乐语义，支持 5 语言术语归一化，可一键导出 MusicXML/MIDI/分谱/离线音频，UI 支持 10 种语言。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `viral` | AGPL-3.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | `cpu-ok` | |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 本地确定性几何引擎 + 多模态视觉模型的混合识别管线
- MusicXML 4.0 / MIDI / 分谱 ZIP / 离线 .wav 一键导出
- 5 种语言（意/德/法/英/俄）演奏术语自动归一化
- 多 Agent 跨页并行加速多页总谱处理

## 适用场景

- 把管弦乐总谱 PDF 转成可在 MuseScore/Dorico 中编辑的 MusicXML
- 识别歪斜的旧扫描件或摇滚乐队 TAB 教材并导出 MIDI
- 把带歌词的合唱谱数字化并保留乐节拍与术语标注

## 场景标签

`文档解析` `多模态` · 领域:知识与检索

## 证据(README 行号)

> L5: **Open-source desktop OMR workbench that turns sheet music PDFs & images — up to 64-page 21-staff orchestral full sc
> L20: NoteLens combines a **local deterministic geometry engine** with **strong multimodal vision models** (via your own 
> L74: 3. **Flexible Model Connection (VLM API & Parallel Agents)** — Connect any OpenAI-compatible, Gemini, Claude, or se

## 星数曲线

```mermaid
xychart-beta
    title "2033672081-glitch/NoteLens 星数(近 14 点)"
    x-axis ["2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18"]
    y-axis "stars" 0 --> 69
    line [5, 13, 15, 18, 24, 29, 35, 36, 38, 43, 47, 52, 57, 64]
```

2026-12-03 5 → 2026-12-18 64（+59）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-03 · 置信度 high · 依据 README sha `b8eed7cd1673` · [字段定义](../../DATASET.md)*
