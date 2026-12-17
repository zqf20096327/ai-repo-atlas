# wjluoxiao/XB_ToolBox

⭐ 509 · Python · Apache-2.0 · 推送 2026-12-15 · [GitHub](https://github.com/wjluoxiao/XB_ToolBox) · [官网](https://space.bilibili.com/302329373) · 个人维护 · 中文 README

**ComfyUI 节点套件：简化工作流并优化 AMD GPU 显存运行视频模型**

面向 ComfyUI 新手的自定义节点套件，共 141 个节点，覆盖统一参数管理、显存优化（分级清理、Block Swap、GGUF 加载器、SageAttention 封装）、长视频分段接力、Wan 视频节点家族、本地 LLM 提示词套件、音频切片与 CosyVoice3 语音合成、漫画分镜等。通过时空分块与 UNet/Checkpoint 显存卸载让消费级 GPU 运行 14B~22B 视频 DiT 模型。提供 ROCm 命名节点别名与 AMD 上的 DirectML 分割路径。作为 ComfyUI 扩展安装使用，非独立应用。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 141 个节点，含参数中枢、VRAM 优化、长视频接力、本地 LLM 套件等 13 个区域
- 时空分块劫持与动态显存卸载，使消费级 GPU 可运行 14B~22B 视频 DiT 模型
- Wan 节点家族内置 VAE tiling，降低解码峰值
- 本地 LLM 与在线 API 双后端提示词增强/反向节点

## 适用场景

- 在消费级 AMD GPU 上运行大型视频生成模型而不触发 OOM
- 将长视频生成拆分为接力分段避免单次推理溢出显存
- 为 ComfyUI 工作流统一管理参数并简化连线
- 新手通过可视化分块演示理解 VAE/时序切片概念

## 场景标签

`视频生成` `语音合成` `提示工程` · 领域:Agent 开发

## 证据(README 行号)

> L7: The primary goal of **XB_ToolBox** is to help AI beginners new to ComfyUI quickly master workflows, making local dep
> L12: - **Extreme VRAM Optimization:** Through "Spatiotemporal Chunk Hijacking", "Dynamic VRAM Offloading for UNet/Checkp
> L22: |🧊 VRAM optimization|25|17 official-node wrappers with tiered cleanup, Block Swap, SageAttention, GGUF loaders V1–V

## 星数曲线

```mermaid
xychart-beta
    title "wjluoxiao/XB_ToolBox 星数(近 25 点)"
    x-axis ["2026-11-18", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17"]
    y-axis "stars" 463 --> 513
    line [467, 469, 470, 471, 473, 475, 479, 481, 482, 483, 485, 486, 487, 488, 491, 492, 494, 497, 501, 502, 503, 505, 508, 509, 509]
```

2026-11-18 467 → 2026-12-17 509（+42）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 low · 依据 README sha `ce3a20f0535a` · [字段定义](../../DATASET.md)*
