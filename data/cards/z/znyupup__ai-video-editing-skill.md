# znyupup/ai-video-editing-skill

⭐ 216 · Python · MIT · 推送 2026-04-27 · [GitHub](https://github.com/znyupup/ai-video-editing-skill) · 个人维护 · 中文 README

**给 AI Agent 用的旅行 Vlog 自动剪辑技能文件**

一份供 AI Agent（Claude Code / OpenClaw 等）加载的 Skill 知识文件，定义从原始手机素材到成品 Vlog 的四步工作流：Whisper 转录语音、抽帧加视觉 API 理解画面、音量检测，随后按三幕式结构编排、生成浏览器 Dashboard 供人确认、再用 ffmpeg 渲染输出成品。依赖 ffmpeg 与 Python 3.9+，需自备视觉模型 API Key（智谱免费/GPT-4o/Qwen-VL 等）。针对旅行 Vlog 优化，含 24 条踩坑经验。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-knowledge` | 知识聚合/清单类 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- SKILL.md 定义完整工作流：分析→编排→预览确认→渲染四步
- Whisper 转录 + 视觉 API 理解画面 + 音量检测的素材分析
- 交互式 Dashboard 网页预览分镜与素材
- 不依赖剪辑软件，ffmpeg + Pillow 完成渲染与标题

## 适用场景

- 旅行回来把素材文件夹丢给 AI Agent，自动剪出 Vlog
- 不用学剪辑软件就得到带标题、BGM 的成品视频
- 在浏览器里预览分镜方案并让 Agent 按反馈调整

## 场景标签

`图像视频处理` · 领域:感知与多模态

## 证据(README 行号)

> L13: 这是一份给 AI Agent（Claude Code / Hermes / OpenClaw / GPT 等）使用的 **Skill 文件**，定义了从原始素材到成品视频的完整自动剪辑工作流。
> L15: 它不是一个传统的软件程序——而是一份**指导 AI Agent 工作的知识文件**，包含：
> L138: ├── SKILL.md                    # 🧠 核心：完整工作流定义（给 AI Agent 读的）

## 星数曲线

```mermaid
xychart-beta
    title "znyupup/ai-video-editing-skill 星数(近 19 点)"
    x-axis ["2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-18", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-26", "2026-12-27", "2026-12-30", "2027-01-01"]
    y-axis "stars" 188 --> 218
    line [190, 191, 192, 193, 194, 197, 199, 200, 202, 206, 207, 208, 209, 210, 211, 212, 213, 216, 216]
```

2026-12-03 190 → 2027-01-01 216（+26）


---
*卡片 v1 · prompt 1.4 · 生成 2026-10-22 · 置信度 high · 依据 README sha `4a501aaab64c` · [字段定义](../../DATASET.md)*
