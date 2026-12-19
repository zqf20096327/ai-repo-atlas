# 2033672081-glitch/NoteLens

⭐ 70 · Python · AGPL-3.0 · 推送 2026-12-19 · [GitHub](https://github.com/2033672081-glitch/NoteLens) · 个人维护

**乐谱 PDF/图片转可编辑 MusicXML/MIDI 的桌面 OMR 工作台**

桌面端光学乐谱识别工作台，读取最长 64 页的管弦乐总谱 PDF 与图片，输出可编辑的 MusicXML 4.0 与 MIDI。采用本地确定性几何引擎（谱线追踪、小节切片、拍数守恒校验、DTD 验证）结合用户自备的多模态视觉模型 API 或桌面 AI Agent 完成识别，保留连奏线、力度、歌词等语义，并将 5 种语言的音乐术语归一化。内置对照校对、光学擦除视图与离线播放导出，支持 10 种界面语言，AGPL-3.0 许可，模型 API 费用由用户自付。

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

- 本地几何引擎 + 多模态 VLM API/桌面 Agent 的混合识别流程
- 5 语言音乐术语自动归一化（意/德/法/英/俄）
- 一键导出 MusicXML 4.0、MIDI、分谱 ZIP 与离线 .wav 音频
- 多 Agent 按页并行处理多页乐谱以加速

## 适用场景

- 把旧扫描的总谱或手机拍谱转成可在 MuseScore/Dorico 编辑的文件
- 识别摇滚乐队 TAB 谱并导出多轨 MIDI
- 对识别结果与原谱并排校对后一键导出

## 场景标签

 · 领域:音乐科技/文档识别

## 证据(README 行号)

> L5: **Open-source desktop OMR workbench that turns sheet music PDFs & images — up to 64-page 21-staff orchestral full sc
> L20: NoteLens combines a **local deterministic geometry engine** with **strong multimodal vision models** (via your own 
> L74: 3. **Flexible Model Connection (VLM API & Parallel Agents)** — Connect any OpenAI-compatible, Gemini, Claude, or se

## 星数曲线

```mermaid
xychart-beta
    title "2033672081-glitch/NoteLens 星数(近 15 点)"
    x-axis ["2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19"]
    y-axis "stars" 0 --> 72
    line [5, 13, 15, 18, 24, 29, 35, 36, 38, 43, 47, 52, 57, 64, 66]
```

2026-12-03 5 → 2026-12-19 66（+61）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 high · 依据 README sha `3612b5deb368` · [字段定义](../../DATASET.md)*
