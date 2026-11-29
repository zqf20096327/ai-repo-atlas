# alexw5702-afk/krea2-anypaint

⭐ 59 · Python · MIT · 推送 2026-11-14 · [GitHub](https://github.com/alexw5702-afk/krea2-anypaint) · [官网](https://huggingface.co/yijunwang2/krea2-anypaint) · 个人维护

**给 ComfyUI 用户的 Krea 2 AnyPaint 任意蒙版局部重绘/扩图节点**

为 ComfyUI 提供的原生节点集，为 Krea 2 Turbo 模型接入 AnyPaint 功能适配器，支持任意蒙版 inpainting、outpainting 及二者混合的图像编辑。包含 Prepare、Encode、Model Patch 三个节点，基于参考注意力与预计算 K/V cache 机制，在去噪每一步保留已知像素，无需自定义采样器或最终合成节点。安装方式为 git clone 到 custom_nodes 目录，另需在 ComfyUI 模型目录放置扩散模型、文本编码器、VAE 与 AnyPaint LoRA 文件。节点代码 MIT 许可，LoRA 权重受 Krea 2 Community License 约束。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 三个原生节点：Prepare / Encode / Model Patch，输出标准 ComfyUI LATENT
- 任意蒙版 inpainting 与 outpainting 可在同一请求中组合
- 去噪过程中逐时间步保留已知像素，无需额外合成节点
- 提供打包的 workflow JSON，可直接拖入 ComfyUI 使用

## 适用场景

- 对照片做局部重绘，如替换窗外景色、增删桌面物件
- 向任意方向扩展画面完成 outpainting
- 配合 SAM 等分割节点生成蒙版进行物体移除或重着色

## 场景标签

`图像生成` · 领域:内容生成

## 证据(README 行号)

> L3: Native ComfyUI nodes for the
> L5: functional adapter. AnyPaint adds arbitrary-mask **inpainting**, **outpainting**,
> L128: ## Install

## 星数曲线

```mermaid
xychart-beta
    title "alexw5702-afk/krea2-anypaint 星数(近 13 点)"
    x-axis ["2026-10-27", "2026-10-28", "2026-10-29", "2026-11-02", "2026-11-06", "2026-11-08", "2026-11-10", "2026-11-11", "2026-11-13", "2026-11-19", "2026-11-23", "2026-11-25", "2026-11-29"]
    y-axis "stars" 46 --> 60
    line [47, 48, 49, 50, 47, 53, 54, 55, 56, 57, 58, 59, 59]
```

2026-10-27 47 → 2026-11-29 59（+12）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-29 · 置信度 high · 依据 README sha `d99e61cd8bff` · [字段定义](../../DATASET.md)*
