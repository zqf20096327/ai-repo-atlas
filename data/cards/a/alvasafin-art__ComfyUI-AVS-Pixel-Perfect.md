# alvasafin-art/ComfyUI-AVS-Pixel-Perfect

⭐ 15 · Python · NOASSERTION · 推送 2026-12-22 · [GitHub](https://github.com/alvasafin-art/ComfyUI-AVS-Pixel-Perfect) · 个人维护

**ComfyUI 节点：AI 局部编辑时保留原图像素，免画遮罩**

一对 ComfyUI 自定义节点（Prepare/Restore），用于图像编辑工作流：Prepare 将图像尺寸补齐至 32 的倍数并传递帧缓存，Restore 在 VAE 解码后去除补边、检测源图与生成图间的微小偏移，把判定为未变化区域的原始像素复制回去并对边缘做混合，恢复算法在 CPU 上运行。节点包与具体模型无关，只要编辑模型接受图像并按准备尺寸返回解码 RGB 图即可使用；README 提供连续多次编辑的前后对比示例。通过 git clone 到 custom_nodes 目录安装。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- Prepare/Restore 双节点流程：尺寸补齐 + 原像素回写与边缘混合
- 免遮罩的局部编辑像素保持，支持多次迭代编辑
- 模型无关设计，自动检测适用于局部编辑场景
- Restore 在 CPU 上运行，不依赖 GPU

## 适用场景

- 多次迭代局部编辑时保持背景与纹理不漂移
- 在 ComfyUI 工作流中为图像编辑节点包一层像素保护
- 对比实验中用同一 Prepare 结果控制变量比较模型输出

## 场景标签

`图像生成` · 领域:内容生成

## 证据(README 行号)

> L13: 1. Add **AVS Pixel Perfect Prepare** from **AVS → Pixel Perfect**. Connect your source image to it and send its `im
> L24: **Restore** removes the added border and checks for small shifts between the source and the generated image. It com
> L26: The pack is model-agnostic. It works with image-editing models that accept an image and return a decoded RGB image 

## 星数曲线

```mermaid
xychart-beta
    title "alvasafin-art/ComfyUI-AVS-Pixel-Perfect 星数(近 6 点)"
    x-axis ["2026-12-20", "2026-12-21", "2026-12-22", "2026-12-24", "2026-12-28", "2026-12-29"]
    y-axis "stars" 2 --> 16
    line [3, 10, 13, 14, 15, 15]
```

2026-12-20 3 → 2026-12-29 15（+12）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 low · 依据 README sha `77a351234686` · [字段定义](../../DATASET.md)*
