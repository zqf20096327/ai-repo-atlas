# ayanoby/hexanima

⭐ 43 · C++ · NOASSERTION · 推送 2026-11-18 · [GitHub](https://github.com/ayanoby/hexanima) · 个人维护

**在骁龙 8 Gen 1 NPU 上离线生成动漫图的 Android 应用**

Android 应用，将 Anima 扩散模型及其微调版运行在骁龙 8 Gen 1 / 8+ Gen 1 的 Hexagon NPU 上（自定义 HMX 内核执行 DiT，文本编码器与采样器在 CPU），免 root、完全离线。另可下载运行 MOSS-Image、Qwen-Image、Mage-Flow-Edit-Turbo、MiniMax-H3-Image、FLUX.3 Klein、LTX-2.5 Video 等模型，支持文生图、按提示编辑照片、视频生成、LoRA 加载、Danbooru 标签补全、历史管理、13 种语言界面。512x768 图在 2B 模型下约 7 秒。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- DiT 由自定义 HMX 内核在 Hexagon NPU 上执行，免 root
- 支持多个可下载模型：文生图、照片编辑、文生视频
- 支持用户自选 .safetensors LoRA，在手机上校验并折叠进权重
- 模型管理器含搜索、断点续传、sha256 校验；低内存流式模式

## 适用场景

- 在手机上无网络生成动漫图片
- 用一句提示编辑手机里的照片
- 加载自己训练的 LoRA 风格模型出图

## 场景标签

`图像生成` `视频生成` · 领域:内容生成

## 证据(README 行号)

> L2:  Anime image generation that runs entirely on your phone's NPU.
> L9: HexAnima runs the Anima diffusion model and fine-tunes of it on the Hexagon NPU of Snapdragon 8 Gen 1 / 8+ Gen 1 pho
> L10: The diffusion transformer is executed by custom HMX kernels; the text encoder and the sampler run on the CPU.

## 星数曲线

```mermaid
xychart-beta
    title "ayanoby/hexanima 星数(近 19 点)"
    x-axis ["2026-11-12", "2026-11-13", "2026-11-14", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-23", "2026-11-26", "2026-11-27", "2026-11-29", "2026-12-02", "2026-12-03", "2026-12-05", "2026-12-06", "2026-12-10", "2026-12-11"]
    y-axis "stars" 14 --> 45
    line [16, 17, 19, 21, 24, 25, 27, 29, 30, 31, 36, 37, 38, 39, 40, 41, 42, 43, 43]
```

2026-11-12 16 → 2026-12-11 43（+27）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-06 · 置信度 high · 依据 README sha `b04e22c56f2b` · [字段定义](../../DATASET.md)*
