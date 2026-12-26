# janmm97/oneclip

⭐ 12 · TypeScript · MIT · 推送 2026-12-21 · [GitHub](https://github.com/janmm97/oneclip) · 个人维护

**本地运行的 AI 视频剪辑 CLI：从长视频找出高光并生成竖屏短视频**

OneClip 是在本地运行的 AI 视频剪辑工具：输入长视频或播客链接/本地文件，用 FFprobe/FFmpeg 提取音频并本地转录（faster-whisper 或 ONNX Whisper），测量响度与画面变化生成候选片段，通过 One CLI 调用 TypeSafe 的 Jev 按六个维度打分排序，再由 AI 编辑代理（OpenRouter via One、Claude Code 或 OpenCode，或内置 template 规划器）生成剪辑计划，最终用 FFmpeg 或 Remotion 渲染 1080×1920、30fps、带逐词字幕的 MP4。需要 Node.js 22.13+、pnpm、FFmpeg 6+、One CLI 与 TypeSafe 账户；无需 GPU，CPU 测试于 Windows 11，macOS/Linux 未端到端验证。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 本地转录、切割、字幕与渲染，仅片段文本与逐镜头单帧送出 AI 服务
- Jev 六维打分 + 上下文完整性门控 + 加权惩罚的排序机制
- 三种 Remotion 模板（podcast/educational/storytelling-short）与三种字幕样式
- 按内容类型（MV/播客/游戏等）自动检测并调整选段策略

## 适用场景

- 把长播客/访谈切成可发布的竖屏短视频
- 为音乐视频自动定位副歌或高潮片段
- 在本地隐私优先地批量生成带逐词字幕的短视频

## 场景标签

`图像视频处理` · 领域:感知与多模态

## 证据(README 行号)

> L3: OneClip is an open-source AI video clipper powered by One, TypeSafe Jev and AI editing agents. It finds the stronges
> L5: - **Local first.** Transcription, cutting, captions and rendering all run on your machine. What leaves it: clip text
> L22:   B --> C[Transcribe locally<br/>faster-whisper or ONNX Whisper]

## 星数曲线

```mermaid
xychart-beta
    title "janmm97/oneclip 星数(近 7 点)"
    x-axis ["2026-11-30", "2026-12-02", "2026-12-05", "2026-12-13", "2026-12-19", "2026-12-24", "2026-12-26"]
    y-axis "stars" 4 --> 13
    line [5, 7, 8, 9, 10, 12, 12]
```

2026-11-30 5 → 2026-12-26 12（+7）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-30 · 置信度 mid · 依据 README sha `53caafeb033b` · [字段定义](../../DATASET.md)*
