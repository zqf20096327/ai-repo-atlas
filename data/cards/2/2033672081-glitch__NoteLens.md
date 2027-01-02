# 2033672081-glitch/NoteLens

⭐ 115 · Python · AGPL-3.0 · 推送 2026-12-27 · [GitHub](https://github.com/2033672081-glitch/NoteLens) · 个人维护 · 中文 README

**面向音乐人的桌面 OMR 工作台：乐谱图像转可编辑 MusicXML/MIDI**

NoteLens 是开源桌面光学乐谱识别（OMR）工作台，将乐谱 PDF/图像（最长 64 页管弦乐总谱）转为可编辑的 MusicXML 4.0 与 MIDI。机制为本地确定性几何引擎（谱表追踪、小节切片、节拍守恒校验、DTD 验证）配合用户自备的多模态视觉模型 API 或桌面 AI Agent 识别。内置 CamScanner 清理、五语言表情术语归一化、并排校对视图与一键导出。Windows 提供便携包，macOS/Linux 需从源码运行；软件免费（AGPL-3.0），模型调用消耗用户自己的配额。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `viral` | AGPL-3.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 本地几何引擎 + 用户自备 VLM API/桌面 Agent 的混合识别流程
- 支持最高 64 页 21 声部管弦乐总谱与吉他 TAB、合唱歌词
- 五语言表情术语自动归一化，导出前做 MusicXML 4.0 DTD 校验
- 多 Agent 按页并行处理以缩短多页总谱耗时

## 适用场景

- 把管弦乐总谱扫描件转成可在 MuseScore 中编辑的 MusicXML
- 将老式扫描或手机拍照的乐谱清理并数字化
- 为 DAW 制作准备 MIDI 与分声部文件

## 场景标签

`文档解析` · 领域:知识与检索

## 证据(README 行号)

> L5: **Open-source desktop OMR workbench that turns sheet music PDFs & images — up to 64-page 21-staff orchestral full sc
> L26: NoteLens combines a **local deterministic geometry engine** with **strong multimodal vision models** (via your own 
> L80: 3. **Flexible Model Connection (VLM API & Parallel Agents)** — Connect any OpenAI-compatible, Gemini, Claude, or se

## 星数曲线

```mermaid
xychart-beta
    title "2033672081-glitch/NoteLens 星数(近 26 点)"
    x-axis ["2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-30", "2027-01-01", "2027-01-02"]
    y-axis "stars" 3 --> 125
    line [13, 15, 18, 24, 29, 35, 36, 38, 43, 47, 52, 57, 64, 66, 70, 73, 77, 80, 85, 87, 90, 95, 98, 109, 115, 115]
```

2026-12-04 13 → 2027-01-02 115（+102）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-28 · 置信度 high · 依据 README sha `8a1cd6eb8d54` · [字段定义](../../DATASET.md)*
