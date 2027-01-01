# ratneshjha/Clapboard

⭐ 87 · Python · MIT · 推送 2026-12-31 · [GitHub](https://github.com/ratneshjha/Clapboard) · 个人维护

**把故事文本转成分镜、剧照与 AI 视频片段的本地应用**

基于 Flask 的本地 Web 应用（浏览器打开）：读取用户故事，用 LLM 拆分为场景节拍并写对白（默认印地语），调用 Qwen-Image/P-H3/Ideogram 生成剧照，通过 ComfyUI 本地工作流或 fal.ai 云端生成 MiniMax H3 视频片段，最后拼接为完整影片。提供角色照片与服装计划保持人物一致、180 度轴线规则、连续性检查、语音样本配音、SRT 字幕及导出 EDL 给 DaVinci Resolve。Windows 提供安装包与便携 zip，Mac/Linux 从源码运行；写作者模型可完全离线（Ollama），云端方案不需强力显卡。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 故事→节拍→对白→剧照→视频片段→成片的完整流水线
- 写作者模型支持 Ollama/llama.cpp/LM Studio 离线运行，或 Gemini/NVIDIA/OpenAI 兼容 API
- 角色照片多年龄段管理、服装计划与线程机制保持跨场景一致
- 云渲染设置中带消费上限，渲染前可用小尺寸草稿与风险分数预览

## 适用场景

- 把自己的故事在本地转成带对白与配乐计划的短片
- 无强力显卡时用 fal.ai/Ideogram 云服务渲染片段与剧照
- 导出片段、EDL 和镜头清单交给 DaVinci Resolve 剪辑

## 场景标签

`图像生成` `视频生成` · 领域:内容生成

## 证据(README 行号)

> L5: Your story -> beats -> dialogue -> stills -> MiniMax H3 clips (ComfyUI or fal.ai) -> one finished film.
> L21: Clapboard itself is a small app that runs on your computer and opens in your browser. The writer can be Ollama (off

## 星数曲线

```mermaid
xychart-beta
    title "ratneshjha/Clapboard 星数(近 9 点)"
    x-axis ["2026-12-21", "2026-12-22", "2026-12-23", "2026-12-25", "2026-12-26", "2026-12-28", "2026-12-30", "2026-12-31", "2027-01-01"]
    y-axis "stars" 72 --> 88
    line [73, 77, 78, 79, 80, 81, 83, 84, 87]
```

2026-12-21 73 → 2027-01-01 87（+14）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-30 · 置信度 high · 依据 README sha `2254b362caaf` · [字段定义](../../DATASET.md)*
