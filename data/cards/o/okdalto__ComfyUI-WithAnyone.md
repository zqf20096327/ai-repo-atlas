# okdalto/ComfyUI-WithAnyone

⭐ 26 · Python · Apache-2.0 · 推送 2026-12-24 · [GitHub](https://github.com/okdalto/ComfyUI-WithAnyone) · [官网](https://registry.comfy.org/publishers/seonghyeon/nodes/ComfyUI-WithAnyone) · 个人维护

**ComfyUI 节点包：多人物一致身份的 FLUX.1-dev 图像生成**

将 WithAnyone 模型接入 ComfyUI 的自定义节点集，支持以 1-4 张单人参考图保持人物身份一致性进行图像生成。提供模型加载、人脸框计算、单人条件化、采样四类节点，可选合并 LoRA，附多个示例工作流；需手动下载 FLUX.1-dev（gated）等模型权重，权重许可为非商业用途。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 支持 1-4 张参考脸的身份一致图像生成
- BBox 节点可指定每张脸在图中的位置
- 支持合并符合 lora_unet_ 键名的 LoRA 并调节权重
- 通过 ComfyUI-Manager 或 git clone 安装

## 适用场景

- 在 ComfyUI 工作流里用多人参考图生成合影类图像
- 控制每个人脸在生成图中的位置布局
- 结合自有 LoRA 定制生成风格

## 场景标签

`图像生成` · 领域:内容生成

## 证据(README 行号)

> L3: ComfyUI nodes for WithAnyone: FLUX.1-dev image generation that keeps the identity of one to four reference faces (no
> L20: Restart ComfyUI. The nodes are in the **WithAnyone** category. Run `pip` in the Python environment ComfyUI uses. A 

## 星数曲线

```mermaid
xychart-beta
    title "okdalto/ComfyUI-WithAnyone 星数(近 2 点)"
    x-axis ["2026-12-25", "2026-12-26"]
    y-axis "stars" 25 --> 27
    line [26, 26]
```

2026-12-25 26 → 2026-12-26 26（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-24 · 置信度 high · 依据 README sha `f1371e199df0` · [字段定义](../../DATASET.md)*
