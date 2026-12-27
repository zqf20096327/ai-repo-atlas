# 2033672081-glitch/NoteLens

⭐ 95 · Python · AGPL-3.0 · 推送 2026-12-26 · [GitHub](https://github.com/2033672081-glitch/NoteLens) · 个人维护 · 中文 README

**将乐谱 PDF/图片转成可编辑 MusicXML 与 MIDI 的桌面 OMR 工作台**

NoteLens 是开源桌面光学乐谱识别工作台，将最多 64 页管弦乐总谱的 PDF/图片转出 MusicXML 4.0 与 MIDI，保留连奏线、力度、歌词等语义，并把意/德/法/英/俄语表情术语规范化为记谱软件通用术语。架构为本地确定性几何引擎（谱表追踪、3×小节切片、拍数守恒校验、DTD 验证）配合用户自备的多模态视觉模型 API 或桌面 AI Agent，支持多 Agent 跨页并行。Windows 提供免安装便携包（内嵌 Python 与本地权重），macOS/Linux 从源码运行，仅 CPU 即可运行。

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

- 本地几何引擎 + 外接 VLM 的两段式识别流程
- MusicXML 4.0/MIDI/分谱 ZIP/.wav 多格式一键导出
- 5 语种表情术语自动规范化
- 多 Agent 跨页并行处理长篇总谱

## 适用场景

- 把扫描旧乐谱转成可在 MuseScore/Sibelius 编辑的文件
- 处理多声部独奏或管弦乐总谱的数字化转录
- 为 DAW 制作提供 MIDI/.wav 音频导出

## 场景标签

`文档解析` · 领域:知识与检索

## 证据(README 行号)

> L5: **Open-source desktop OMR workbench that turns sheet music PDFs & images — up to 64-page 21-staff orchestral full sc
> L20: NoteLens combines a **local deterministic geometry engine** with **strong multimodal vision models** (via your own 
> L74: 3. **Flexible Model Connection (VLM API & Parallel Agents)** — Connect any OpenAI-compatible, Gemini, Claude, or se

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
*卡片 v1 · prompt 1.4 · 生成 2026-12-20 · 置信度 high · 依据 README sha `66df01f745e1` · [字段定义](../../DATASET.md)*
