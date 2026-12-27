# 2033672081-glitch/NoteLens

⭐ 98 · Python · AGPL-3.0 · 推送 2026-12-27 · [GitHub](https://github.com/2033672081-glitch/NoteLens) · 个人维护 · 中文 README

**把乐谱 PDF/图片转成可编辑 MusicXML 与 MIDI 的桌面 OMR 工作台**

桌面光学乐谱识别工作台，将最长 64 页的管弦乐总谱 PDF 与图片转为可编辑的 MusicXML 4.0 与 MIDI。本地确定性几何引擎负责谱线追踪、小节切分与节拍守恒校验，多模态识别通过用户自备的 VLM API 或桌面 AI Agent 完成，另提供五语言表情术语归一化、并排校对、光擦除覆盖与离线播放导出。Windows 提供免安装便携包，macOS/Linux 需从源码运行；仅 CPU 即可运行，弱模型适配仍在进行中。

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

- 本地几何引擎与用户自配 VLM API 协作完成转谱，支持 64 页 21 声部总谱
- 输出 MusicXML 4.0（含 DTD 校验）、MIDI、分谱 ZIP 与离线 .wav 音频
- 五语言（意/德/法/英/俄）表情术语自动归一化
- 多 Agent 跨页并行处理多页乐谱

## 适用场景

- 把管弦乐总谱或钢琴谱扫描件转成可在 MuseScore/Sibelius 中编辑的乐谱
- 整理摇滚乐队 TAB 教材并保留吉他/贝斯 TAB 轨道
- 对倾斜老旧扫描件去歪斜后转谱并校对连奏与力度记号

## 场景标签

 · 领域:音乐/乐谱数字化工具

## 证据(README 行号)

> L5: **Open-source desktop OMR workbench that turns sheet music PDFs & images — up to 64-page 21-staff orchestral full sc
> L24: NoteLens combines a **local deterministic geometry engine** with **strong multimodal vision models** (via your own 
> L78: 3. **Flexible Model Connection (VLM API & Parallel Agents)** — Connect any OpenAI-compatible, Gemini, Claude, or se

## 星数曲线

```mermaid
xychart-beta
    title "2033672081-glitch/NoteLens 星数(近 23 点)"
    x-axis ["2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27"]
    y-axis "stars" 0 --> 104
    line [5, 13, 15, 18, 24, 29, 35, 36, 38, 43, 47, 52, 57, 64, 66, 70, 73, 77, 80, 85, 87, 90, 95]
```

2026-12-03 5 → 2026-12-27 95（+90）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 high · 依据 README sha `b2ca32a91704` · [字段定义](../../DATASET.md)*
