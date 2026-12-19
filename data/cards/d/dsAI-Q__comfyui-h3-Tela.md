# dsAI-Q/comfyui-h3-Tela

⭐ 29 · Python · NOASSERTION · 推送 2026-12-16 · [GitHub](https://github.com/dsAI-Q/comfyui-h3-Tela) · 个人维护 · 中文 README

**在 ComfyUI 中运行 MiniMax-H3 视频生成的封装插件**

ComfyUI 自定义节点插件，封装 sfumato-ai/tela 引擎以运行 MiniMax-H3 文生视频（T2VA）、首尾帧（FL2VA）与多模态参考（Ref2VA，最多 9 图/3 视频/3 音频）三种生成模式，输出 24fps 图像批次、音频与 mp4。插件不含引擎本体，检测缺失时自动下载官方正式版（约 600 MB）到 .runtime 目录，支持离线 zip 安装与断点续传。提供显存/内存预算自动计算与手动分档（6~24 GB）、长视频分窗重叠帧、多 LoRA 栈式加载、潜空间接力输出，以及全中文参数注释。支持潜空间接力的引擎能力目前上游尚未发布。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | `gpu-24g` | |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 自动下载并管理 tela 引擎，支持离线 zip 安装与断点续传
- 一个采样节点覆盖 T2VA/FL2VA/Ref2VA 三种模式，参数全部中文注释
- 显存/内存预算自动按空闲资源计算，支持 6/8/12/16/24 GB 手动分档与分块流式
- 长视频分段（2~16 段）与重叠帧混合，输出 H3 视频潜空间供二次采样

## 适用场景

- 在 ComfyUI 工作流里用提示词或参考图/视频/音频生成带音频的视频
- 低显存机器上通过分档预算与分段分窗生成长视频
- 串接多个加速/人物/风格 LoRA 做视频生成调优

## 场景标签

`视频生成` · 领域:内容生成

## 证据(README 行号)

> L3: 在 ComfyUI 里跑 **MiniMax-H3** 视频生成。引擎来自 sfumato-ai/tela（C++20 + CUDA 自研推理），这个插件只做 ComfyUI 封装，**不包括引擎本身**。
> L34: |**dsai H3 Tela 采样器 🐒**|一个节点覆盖 文生视频（T2VA）/ 首尾帧（FL2VA）/ 多模态参考（Ref2VA），参数全部中文|
> L36: 采样节点输出 `images`（24 fps 的 IMAGE 批次）、`audio`（AUDIO）、`mp4`（成片路径）和 `video_latent`（H3 视频潜空间）。接 ComfyUI 自带的 **Create Vide

## 星数曲线

```mermaid
xychart-beta
    title "dsAI-Q/comfyui-h3-Tela 星数(近 8 点)"
    x-axis ["2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-18", "2026-12-19"]
    y-axis "stars" 5 --> 31
    line [7, 19, 20, 22, 24, 25, 28, 29]
```

2026-12-10 7 → 2026-12-19 29（+22）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-10 · 置信度 high · 依据 README sha `c1738e10edda` · [字段定义](../../DATASET.md)*
