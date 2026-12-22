# Aletech-Solutions/dsh-generative

⭐ 5 · JavaScript · MIT · 推送 2026-12-17 · [GitHub](https://github.com/Aletech-Solutions/dsh-generative) · 组织维护

**dsh 网页界面的本地生成工作室：图像/视频/音乐/语音/3D 全走自建 ComfyUI**

dsh web UI 的插件页面，通过用户自己运行的 ComfyUI 服务器在本机 GPU 上生成内容：图像（生成、编辑、放大、去背景）、带音频的视频（文生/图生/参考生视频）、音乐（ACE-Step）、语音（Kokoro 本地 CPU、克隆、对话剧）、3D（GLB 网格+splat）。任务排队于 ComfyUI 并实时显示进度，产物进画廊并按日复制到本地磁盘文件夹。Enhance 按钮可调用任意 OpenAI 兼容本地 LLM 重写提示词；显存需求按工具分级（12–16 GB 常规，视频 16 GB+32 GB 内存，Drama 3 约 48 GB 内存）。无云 API、无积分、无上传。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | `gpu-24g` | |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 14 种生成工具覆盖图像、视频（含音频）、音乐、语音与 3D
- 队列实时显示 ComfyUI 每步进度，产物本地留档
- Enhance 按钮接任意 OpenAI 兼容本地 LLM，按工具生成对应提示词格式
- 缺模型的工具单独报错，其余工具继续可用

## 适用场景

- 在没有云服务的本地 GPU 上生成图像和视频
- 给 dsh 面板加一个自托管的多模态生成页面
- 用参考图/参考声做视频、克隆语音和 3D 建模

## 场景标签

`图像生成` `多模态` `视频生成` · 领域:内容生成

## 证据(README 行号)

> L3: A generative studio page for the dsh web UI. It makes images, video with sound, music, voices and 3D models on **you
> L7: Pick a model on the left, write a prompt (or press **Enhance** to have a local LLM write it for you), drop in refere

## 星数曲线

```mermaid
xychart-beta
    title "Aletech-Solutions/dsh-generative 星数(近 4 点)"
    x-axis ["2026-12-10", "2026-12-12", "2026-12-15", "2026-12-22"]
    y-axis "stars" 2 --> 6
    line [3, 4, 5, 5]
```

2026-12-10 3 → 2026-12-22 5（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-11 · 置信度 mid · 依据 README sha `4dca5f0fed75` · [字段定义](../../DATASET.md)*
