# phareworks/ComfyUI-Photoshoot

⭐ 318 · Python · MIT · 推送 2026-12-11 · [GitHub](https://github.com/phareworks/ComfyUI-Photoshoot) · 个人维护

**ComfyUI 节点套件：一次定义人物，批量生成系列提示词**

ComfyUI 自定义节点集，将人物定义（Person/Wardrobe，38 个字段）与拍摄指导（构图、视角、姿态、表情、布光、场景、画幅等 10 个轴）分离，输出结构化英文提示词串、像素尺寸与确定性种子；最终画面由用户所用的 checkpoint、LoRA 与采样器决定。内置 Studio 一体化模式与模块化画布模式、5 个模板工作流、Lightbox 选片面板、服装内容包与视觉参考海报。除 ComfyUI 本体外无额外运行时依赖，支持通过 ComfyUI Manager 或 git clone 安装。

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

- 10 轴系列规划器：构图/视角/姿态/表情/焦点/画幅/服装/场景/光线/种子可独立变化或锁定
- 确定性 Kronecker 序列与构图耦合的字段缩短机制，支持重拍单张或扩拍
- 22 个节点，含 LoRA 训练数据导出（NNNN.png + NNNN.txt）与黑白后处理
- 8 个内置 Starter Packs 与可视化 tile 选择器（151 个暗房图标）

## 适用场景

- 为同一角色批量生成多构图、多表情的图像提示词系列
- 生成多视角图片+文本对，用于 LoRA 训练数据集
- 在 ComfyUI 中用 Lightbox 筛选并整轮迭代选片

## 场景标签

`提示工程` `图像生成` · 领域:Agent 开发

## 证据(README 行号)

> L24: **Build a person once. Now shoot 40 photos of her.** Photoshoot generates structured natural-language prompt series
> L33: > **Text nodes by design:** Every builder and Series node emits English prompt strings, pixel dimensions, and deter
> L37: No runtime dependencies beyond ComfyUI itself. Install via **ComfyUI Manager** (*Photoshoot*) or clone directly:

## 星数曲线

```mermaid
xychart-beta
    title "phareworks/ComfyUI-Photoshoot 星数(近 11 点)"
    x-axis ["2026-12-13", "2026-12-14", "2026-12-16", "2026-12-17", "2026-12-19", "2026-12-23", "2026-12-26", "2026-12-28", "2026-12-31", "2027-01-01", "2027-01-02"]
    y-axis "stars" 304 --> 319
    line [305, 306, 308, 309, 310, 312, 313, 315, 316, 318, 318]
```

2026-12-13 305 → 2027-01-02 318（+13）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-12 · 置信度 high · 依据 README sha `5106cc9d6145` · [字段定义](../../DATASET.md)*
