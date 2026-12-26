# christdh213-droid/PlotReel

⭐ 3 · Python · GPL-3.0 · 推送 2026-12-19 · [GitHub](https://github.com/christdh213-droid/PlotReel) · 个人维护

**把 JSON 故事转为带旁白的竖屏动画视频的本地渲染管线**

输入 JSON 格式的英文短篇故事（角色、场景、动作），PlotReel 用本地 Kokoro ONNX 语音合成录制对白，按语音时间轴编排镜头，在 Blender EEVEE 中渲染，经 FFmpeg 编码为 MP4 并验证 H.264/AAC 规格，再叠加音乐与字幕。核心流程无需 API key；可选的故事写作功能支持 Ollama 本地模型或兼容 OpenAI 的端点。当前 Alpha 仅在 Windows 11 上验证，支持英语、13 个场景和固定动作集。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `viral` | GPL-3.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | `idea` | |

## 能力要点

- 本地 Kokoro ONNX 语音合成，配音后自动对齐动作时间轴
- Blender EEVEE 渲染 + FFmpeg 编码并验证输出规格
- 可选故事写作：Ollama 本地模型、OpenAI 兼容端点或手动 handoff
- doctor/smoke 命令检查依赖、定位 Blender 并跑通真实渲染路径

## 适用场景

- 把自写的英文短篇故事渲染成竖屏动画短片
- 本地离线生成多集系列动画（如示例 Lost Property 两集连映）
- 用本地 LLM 自动生成故事脚本并评审后开拍

## 场景标签

`语音合成` `视频生成` `AI 写作` · 领域:内容生成

## 证据(README 行号)

> L5: Turn a short English story into a vertical animated film. Describe the cast, location and actions in JSON. PlotReel 
> L83: For local experiments, install Ollama separately and choose a model that fits your hardware.
> L95: - `provider` can be `ollama`, `openai` for a compatible endpoint, or `handoff` for manually saved responses. Set th

## 星数曲线

```mermaid
xychart-beta
    title "christdh213-droid/PlotReel 星数(近 2 点)"
    x-axis ["2026-12-21", "2026-12-26"]
    y-axis "stars" 2 --> 4
    line [3, 3]
```

2026-12-21 3 → 2026-12-26 3（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-22 · 置信度 high · 依据 README sha `b7146a6f8271` · [字段定义](../../DATASET.md)*
