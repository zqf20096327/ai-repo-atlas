# kgilper/krea-reference

⭐ 25 · Python · MIT · 推送 2026-11-25 · [GitHub](https://github.com/kgilper/krea-reference) · 个人维护

**ComfyUI 节点：用参考图引导 Krea 2 图像生成**

一套 ComfyUI 自定义节点，用于以参考图引导 Krea 2 生成：V11 提供参考卡（最多 12 张，指派主体/风格/光照/布局/反例等角色）与概念滑块（最多 8 张，无训练、无需额外权重）两种工具，配参考栈编码器接入采样器，含符号保持平衡与内容感知缓存。V12/V13 为实验性原生路径，需当前 GitHub 源码及特定宿主依赖，registry 包不含。节点不随附模型权重，需自备 Krea 2 扩散模型、Krea Qwen3-VL 编码器与 Qwen 图像 VAE。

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

- 最多 12 张参考卡按角色（主体/风格/光照/布局/反例）引导生成
- 无训练概念滑块，最多 8 张卡，带组合预算与重复/对立抵消
- 通过 ComfyUI Manager/Registry 安装，V11 为推荐起始版本
- V13 提供经验证的原生光照调节示例

## 适用场景

- 在 ComfyUI 中保持主体不变的同时借用参考图的风格/配色/光照
- 用文字描述的滑块微调图像属性如亮度
- 构建产品图或平面设计的参考引导工作流

## 场景标签

`图像生成` · 领域:内容生成

## 证据(README 行号)

> L1: # ComfyUI Krea Reference
> L55: **Reference cards** assign jobs such as subject, visual style, lighting, layout or a counter-example to input image
> L82: Restart ComfyUI and refresh the browser. Select installed Krea 2 diffusion, Krea Qwen3-VL encoder and Qwen image VA

## 星数曲线

```mermaid
xychart-beta
    title "kgilper/krea-reference 星数(近 4 点)"
    x-axis ["2026-11-22", "2026-11-27", "2026-12-18", "2026-12-21"]
    y-axis "stars" 21 --> 26
    line [22, 23, 25, 25]
```

2026-11-22 22 → 2026-12-21 25（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `6e80d28a7b7a` · [字段定义](../../DATASET.md)*
