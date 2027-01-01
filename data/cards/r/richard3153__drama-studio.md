# richard3153/drama-studio

⭐ 4 · Python · MIT · 推送 2026-12-31 · [GitHub](https://github.com/richard3153/drama-studio) · 个人维护 · 中文 README

**短剧创作者的单机 AI 短剧全流程生产工具**

本地运行的短剧生产流水线：输入一句话创意，经本地 Ollama 生成剧本与分镜、ComfyUI 生成角色/场景资产与 i2v 视频、InfiniteTalk 做口型对齐、edge-tts 配音，最终输出 MP4 及剪映草稿 JSON / FCPXML。面向竖屏短剧创作与 AI 叙事视频实验者。内置双层提示词词库、IPAdapter 锁脸与场景锚定等一致性机制，按 8GB 显存 GPU 调优，提供显存感知选档与串行任务调度。要求 Windows、ComfyUI 与 Ollama 本地服务，全流程不调用云端 API。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | `gpu-8g` | |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 一句话创意到成片 MP4 的全流程编排，支持导出剪映草稿 JSON 与 FCPXML
- 剧本/大纲走本地 Ollama，画面与视频走本地 ComfyUI，零云端 API
- IPAdapter 锁脸、三视图同画布裁切与场景锚定三级回退等一致性机制
- 带文字道具双本地文字模型分流（中文 MOSS-Image / 英文 Ideogram 4）

## 适用场景

- 竖屏短剧从创意到成片的一站式本地生产
- AI 叙事视频与低成本动画短剧实验
- 生成后导出草稿到剪映/Premiere/DaVinci 人工精剪

## 场景标签

`图像生成` `视频生成` `语音合成` · 领域:内容生成

## 证据(README 行号)

> L3: > **100% 本地生成**：剧本推理走本地 Ollama，画面/视频走本地 ComfyUI，配音默认走 edge-tts 免费音色引擎、可在音色源里一键切到本机自建 TTS 服务 —— **全流程零云端 API、零按次付费、数据
> L15: 把**一句话创意**变成**成片 MP4** 的单机全流程工具：
> L22: 适用于：竖屏短剧创作、AI 叙事视频实验、低成本动画/写实短剧生产、ComfyUI 工作流工程化实践。

## 星数曲线

```mermaid
xychart-beta
    title "richard3153/drama-studio 星数(近 3 点)"
    x-axis ["2026-12-07", "2026-12-30", "2027-01-01"]
    y-axis "stars" 2 --> 5
    line [3, 4, 4]
```

2026-12-07 3 → 2027-01-01 4（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-07 · 置信度 high · 依据 README sha `dfeccdafae8b` · [字段定义](../../DATASET.md)*
