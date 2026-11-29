# jeankassio/ComfyUI-AceStep_SFT

⭐ 64 · Python · MIT · 推送 2026-10-25 · [GitHub](https://github.com/jeankassio/ComfyUI-AceStep_SFT) · [官网](https://somora.media) · 个人维护

**ComfyUI 节点：运行 AceStep 1.5 SFT 音乐生成模型**

面向 ComfyUI 用户的自定义节点套件，实现 AceStep 1.5 SFT 音乐生成模型。核心节点包括 Cascade Model Loader（将 SFT/Base/Turbo 三个扩散检查点载入共享架构、共用一对 CLIP/VAE）、支持 precompute_conditioning 的生成节点、官方 silence latent、可选参考音频加载器，以及实验性的 Adapt Voice（对录音拟合临时音色向量，60 秒预算，可用本地 Whisper 转写）。提供 APG、LM codes、timbre_cls_token 等质量实验选项。README 明确实验性功能不保证音质提升，需听感对比。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- Cascade Model Loader 共享加载 SFT/Base/Turbo 三个检查点，支持独立下游 LoRA
- precompute_conditioning 使编码器/语义解 token 器每条件分支只运行一次
- 内置官方 silence_latent.pt（600 秒 @25Hz）替代默认近似
- Adapt Voice 实验节点：拟合 2,048 维音色向量，不写入模型文件

## 适用场景

- 在 ComfyUI 工作流中用 AceStep SFT 生成歌曲
- 级联 SFT→Base→Turbo 流程降低检查点切换开销
- 用参考音频做 Cover/Remix/Repaint 或实验性音色适配

## 场景标签

 · 领域:音频/音乐生成

## 证据(README 行号)

> L6: A modular node suite for ComfyUI that implements **AceStep 1.5 SFT** (Supervised Fine-Tuning), a state-of-the-art mu
> L31: Generate and Generate Advanced now expose `precompute_conditioning=true`. For ordinary single-song generation, the 

## 星数曲线

```mermaid
xychart-beta
    title "jeankassio/ComfyUI-AceStep_SFT 星数(近 5 点)"
    x-axis ["2026-10-27", "2026-11-01", "2026-11-06", "2026-11-08", "2026-11-29"]
    y-axis "stars" 62 --> 66
    line [64, 65, 63, 64, 64]
```

2026-10-27 64 → 2026-11-29 64（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-29 · 置信度 low · 依据 README sha `8a2bfcb77785` · [字段定义](../../DATASET.md)*
