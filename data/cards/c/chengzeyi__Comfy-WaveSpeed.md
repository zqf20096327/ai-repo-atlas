# chengzeyi/Comfy-WaveSpeed

⭐ 1,242 · Python · MIT · 推送 2026-12-02 · [GitHub](https://github.com/chengzeyi/Comfy-WaveSpeed) · [官网](https://wavespeed.ai/?utm_source=github&utm_medium=about&utm_campaign=Comfy-WaveSpeed) · 个人维护

**ComfyUI 本地扩散模型推理加速插件（缓存+编译）**

以 ComfyUI 自定义节点形式提供的本地推理优化方案，当前提供两类能力：First Block Cache 动态缓存（利用首个 transformer 块残差输出作为缓存指示，跳过后续块计算，README 称可带来 1.5x–3.0x 加速）和增强版 torch.compile（与 LoRA 兼容）。支持 FLUX、LTXV、HunyuanVideo、SD3.5、SDXL 等模型，附带示例工作流 JSON。通过 git clone 到 custom_nodes 目录安装。项目状态标注为活跃开发呈间歇性。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- First Block Cache：以首块残差差值决定是否跳过后续 transformer 块计算
- 增强 torch.compile 节点，与 LoRA 兼容
- 支持 FLUX/LTXV/HunyuanVideo/SD3.5/SDXL 并给出各模型阈值配置表
- workflows 目录提供多模型示例工作流

## 适用场景

- 给 ComfyUI 本地的 FLUX/SDXL 出图流程提速
- 在保持精度可接受的前提下降低扩散模型推理成本
- 需要与 LoRA 搭配使用的编译加速场景

## 场景标签

`图像生成` `推理引擎` · 领域:内容生成

## 证据(README 行号)

> L3: The all in one inference optimization solution for ComfyUI, universal, flexible, and fast.
> L60: Inspired by TeaCache and other denoising caching algorithms, we introduce First Block Cache (FBCache) to use the re
> L64: To use first block cache, simply add the `wavespeed->Apply First Block Cache` node to your workflow after your `Loa

## 星数曲线

```mermaid
xychart-beta
    title "chengzeyi/Comfy-WaveSpeed 星数(近 8 点)"
    x-axis ["2026-12-03", "2026-12-12", "2026-12-13", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-31", "2027-01-02"]
    y-axis "stars" 1237 --> 1243
    line [1238, 1239, 1240, 1239, 1240, 1241, 1242, 1242]
```

2026-12-03 1,238 → 2027-01-02 1,242（+4）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-04 · 置信度 high · 依据 README sha `9f8bde839a9d` · [字段定义](../../DATASET.md)*
