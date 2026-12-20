# dsAI-Q/comfyui-h3-Tela

⭐ 31 · Python · NOASSERTION · 推送 2026-12-16 · [GitHub](https://github.com/dsAI-Q/comfyui-h3-Tela) · 组织维护 · 中文 README

**在 ComfyUI 中运行 MiniMax-H3 视频生成的封装插件**

ComfyUI 自定义节点套件，将 sfumato-ai/tela 引擎封装为三个节点：引擎检测、LoRA 加载器、采样器，支持文生视频、首尾帧和多模态参考三种模式，输出图像批次、音频与 mp4。插件不含引擎本身，首次使用时自动下载官方引擎包（约 600 MB）到 .runtime/，支持断点续传与离线 zip 安装。内置按本机空闲显存/内存自动计算资源预算的机制，并提供中文参数注释、示例 workflow 与排错表。需自备 H3 模型权重放于 ComfyUI models/ 目录。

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

- 采样节点覆盖 T2VA / FL2VA / Ref2VA 三种模式，参数带中文悬停说明
- 自动下载 tela 引擎并按空闲显存/内存自动调资源预算
- 支持多 LoRA 栈式串联与 video_latent 潜空间接力二次采样
- 分窗重叠帧机制支持长视频，分段数量与时长的上限未设

## 适用场景

- 在 ComfyUI 工作流中用提示词或参考图/视频/音频生成视频
- 显存有限的显卡上通过分块流式与预算控制运行 H3 模型
- 串联多个加速/风格/人物 LoRA 出片
- 导入示例 workflow 后替换参考图直接运行

## 场景标签

`视频生成` · 领域:内容生成

## 证据(README 行号)

> L3: 在 ComfyUI 里跑 **MiniMax-H3** 视频生成。引擎来自 sfumato-ai/tela（C++20 + CUDA 自研推理），这个插件只做 ComfyUI 封装，**不包括引擎本身**。
> L34: |**dsai H3 Tela 采样器 🐒**|一个节点覆盖 文生视频（T2VA）/ 首尾帧（FL2VA）/ 多模态参考（Ref2VA），参数全部中文|

## 星数曲线

```mermaid
xychart-beta
    title "dsAI-Q/comfyui-h3-Tela 星数(近 9 点)"
    x-axis ["2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-18", "2026-12-19", "2026-12-20"]
    y-axis "stars" 5 --> 33
    line [7, 19, 20, 22, 24, 25, 28, 29, 31]
```

2026-12-10 7 → 2026-12-20 31（+24）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `e0e83d7f6b7e` · [字段定义](../../DATASET.md)*
