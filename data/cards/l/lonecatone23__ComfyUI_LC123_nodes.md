# lonecatone23/ComfyUI_LC123_nodes

⭐ 86 · Python · MIT · 推送 2026-12-31 · [GitHub](https://github.com/lonecatone23/ComfyUI_LC123_nodes) · 个人维护

**为 ComfyUI 工作流提供 165 个功能节点：优化、采样、区域提示等**

ComfyUI 的自定义节点包，含 165 个 Python 节点与 7 个 JS-only 节点，面向 ComfyUI 用户。功能覆盖画布工具（对齐、连线特效）、系统与模型优化报告（检测硬件、测速并推荐模型文件）、LoRA 加载器、光照/皮肤/调色/图像特效、Prompt Builder、区域提示、采样与 sigma 曲线、元数据保存等。LC Model Optimizer 节点依据报告为本机加载合适的模型文件与加速项。安装方式见页面 Install 部分。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 165 个 Python 节点 + 7 个 JS-only 画布节点
- System & Model Optimization Report：测试本机硬件与加速项并给出模型文件建议
- LC Model Optimizer 按机器自动加载匹配的文件与加速
- 覆盖区域提示、调色 LUT、重新布光等图像处理节点

## 适用场景

- 低显存机器上运行 Stable Diffusion/Flux 类工作流
- 给 ComfyUI 工作流做调色、布光与皮肤修饰
- 用区域画布对不同区域分别写提示词
- 检测本机该装哪些模型文件与加速组件

## 场景标签

`图像生成` `图像视频处理` · 领域:内容生成

## 证据(README 行号)

> L3: Custom nodes for ComfyUI by lonecatone23.
> L9: - **Version:** 1.58.35 · **165 Python nodes** · **7 JS-only** (LC Bypasser, LC Mute, LC Groups Bypasser, LC Easy Gro
> L21: 4. LC Model Optimizer (loads the right files and speed-ups for your machine)
> L89:  - Models covered: MiniMax H3 (FL2VA and Ref2VA), Krea 2 (Turbo and Raw), LTX 2.5, LTX 2.3, Anima, Z-Image Turbo, Q

## 星数曲线

```mermaid
xychart-beta
    title "lonecatone23/ComfyUI_LC123_nodes 星数(近 3 点)"
    x-axis ["2026-12-26", "2026-12-31", "2027-01-02"]
    y-axis "stars" 84 --> 87
    line [85, 86, 86]
```

2026-12-26 85 → 2027-01-02 86（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-01 · 置信度 high · 依据 README sha `5fb16b6312f8` · [字段定义](../../DATASET.md)*
