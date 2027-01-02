# hibalos/ComfyUI-MiniMaxH3-Looped

⭐ 12 · Python · Apache-2.0 · 推送 2026-12-28 · [GitHub](https://github.com/hibalos/ComfyUI-MiniMaxH3-Looped) · 个人维护

**给 ComfyUI 用户提供 MiniMax-H3 视频音频生成的低显存自定义节点与工作流**

面向 ComfyUI 用户的自定义节点集合：提供 ModelsLab/MiniMax-H3-Looped（Looped-H3 v2.1）回环生视频管线与 Clean Audio Tail 音频尾处理节点的移植实现，附带可直接导入的 JSON 工作流与 Google Colab T4/L4 notebook。通过 ComfyUI DynamicVRAM offload、INT8 残差 LoRA 与模态分离 int8 KV 缓存，在 16 GB 消费级 GPU 与 Colab T4 上运行该模型。零外部依赖，仅使用 ComfyUI 自带组件与 PyTorch、safetensors、numpy；需已安装支持 MiniMax H3 的较新版 ComfyUI。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | `gpu-8g` | |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 零外部依赖：仅用 stock ComfyUI + PyTorch + safetensors + numpy
- int8 KV 缓存与残差 LoRA，在 16 GB GPU 与 Colab T4 上实测运行
- 适配器仅需 0.55 GiB 下载，复用已有 MiniMax H3 基础模型
- Clean Audio Tail 节点可在任意 MiniMax H3 AV checkpoint 上以 0 B 适配器使用

## 适用场景

- 在 16 GB 消费级显卡上运行 MiniMax H3 回环视频生成
- 在 Google Colab 免费 T4 上以低分辨率参数生成预览视频
- 为已有 24 fps 视频片段替换或合成 32 kHz 立体声音频

## 场景标签

`视频生成` · 领域:内容生成

## 证据(README 行号)

> L14: Zero-dependency, low-VRAM ComfyUI custom nodes, ready-to-import workflows, and a Colab notebook for **ModelsLab/Min
> L20: - **Zero external dependencies**: Uses only stock ComfyUI + PyTorch + `safetensors` + `numpy`. No `ComfyUI-piFlow`,

## 星数曲线

```mermaid
xychart-beta
    title "hibalos/ComfyUI-MiniMaxH3-Looped 星数(近 3 点)"
    x-axis ["2026-12-31", "2027-01-01", "2027-01-02"]
    y-axis "stars" 9 --> 13
    line [10, 12, 12]
```

2026-12-31 10 → 2027-01-02 12（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-31 · 置信度 mid · 依据 README sha `bf647e0e14bc` · [字段定义](../../DATASET.md)*
