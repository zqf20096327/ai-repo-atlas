# wjluoxiao/XB_ToolBox

⭐ 509 · Python · Apache-2.0 · 推送 2026-12-14 · [GitHub](https://github.com/wjluoxiao/XB_ToolBox) · [官网](https://space.bilibili.com/302329373) · 个人维护 · 中文 README

**面向 ComfyUI 新手的 141 节点扩展套件，含显存优化**

一套 ComfyUI 自定义节点（141 个），覆盖统一参数面板、VRAM 优化（分级清理、Block Swap、SageAttention、GGUF 加载器）、长视频接力生成、Wan 节点家族重实现、音频/语音（CosyVoice3）、本地 LLM 提示词套件等。目标是帮助 ComfyUI 新手简化工作流搭建与本地部署；通过时空分块劫持与动态卸载，使消费级 GPU 可运行 14B~22B 3D-DiT 视频模型，并针对 AMD GPU（ROCm/DirectML）提供专门路径。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 141 个节点覆盖参数、VRAM 优化、长视频接力、音频、本地 LLM 等
- 分级 VRAM 清理与 Block Swap，降低大模型 OOM
- 本地 LLM 与在线 API 双后端的提示词增强/反解节点
- 面向 AMD GPU 生态的实验性内核优化（ROCm 命名节点、DirectML 分割路径）

## 适用场景

- 在消费级 AMD/低端显卡上运行大型视频生成模型
- 新手搭建并理解 ComfyUI 图像/视频工作流
- 分段接力生成两分钟级数字人/说话头长视频
- 本地 LLM 做提示词增强与反解

## 场景标签

`图像生成` `视频生成` `提示工程` `工作流自动化` · 领域:Agent 开发

## 证据(README 行号)

> L7: The primary goal of **XB_ToolBox** is to help AI beginners new to ComfyUI quickly master workflows, making local dep
> L12: - **Extreme VRAM Optimization:** Through "Spatiotemporal Chunk Hijacking", "Dynamic VRAM Offloading for UNet/Checkp
> L53: - **🧊 Official Sampler / VAE Wrappers (12)**: call the official ComfyUI nodes verbatim — dynamic `INPUT_TYPES`, `**

## 星数曲线

```mermaid
xychart-beta
    title "wjluoxiao/XB_ToolBox 星数(近 25 点)"
    x-axis ["2026-11-17", "2026-11-18", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16"]
    y-axis "stars" 461 --> 513
    line [465, 467, 469, 470, 471, 473, 475, 479, 481, 482, 483, 485, 486, 487, 488, 491, 492, 494, 497, 501, 502, 503, 505, 508, 509]
```

2026-11-17 465 → 2026-12-16 509（+44）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-15 · 置信度 low · 依据 README sha `5d466b1d4bf3` · [字段定义](../../DATASET.md)*
