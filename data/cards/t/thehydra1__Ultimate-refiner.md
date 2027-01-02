# thehydra1/Ultimate-refiner

⭐ 12 · Python · MIT · 推送 2026-12-25 · [GitHub](https://github.com/thehydra1/Ultimate-refiner) · 个人维护

**为 ComfyUI 提供 17 个 SDXL/DiT 精修节点的扩展套件**

以 ComfyUI custom nodes 形式安装的 17 节点套件，覆盖模型引导（Detail Daemon、三频段 CFG、FreeU、CADS）、整画布 Hybrid Highres Fix（2.1× 以上自动切换 Latent MultiDiffusion）、交互式区域提示词工作台、右键呼出的 Krita 风格重绘工作台、SAM 3.1 细节修复、Smart Loader、LoRA Stacker、GPU 调色与 XY 基准测试。支持 SDXL 系与 Flow-Matching DiT 系列。零额外 pip 依赖，通过 git clone 或 ZIP 放入 custom_nodes 后重启 ComfyUI 即用，附 5 个起始工作流模板。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 17 个节点整合模型引导、放大精修、区域提示词与调色流水线
- 右键任意图像节点打开全屏重绘工作台（选区/画笔/克隆印章等工具）
- 支持 SDXL 系与 Flow-Matching DiT（Krea 2/Flux/Qwen-Image/Anima/Wan 等）及 .gguf 加载
- 零额外 pip 依赖，内置 Danbooru/e621 标签自动补全与 5 个起始工作流

## 适用场景

- 在 ComfyUI 中做整画布无接缝的高分辨率精修
- 多区域提示词分区控制生成画面并为每区域挂独立 LoRA
- 直接在 ComfyUI 内对生成图进行涂抹修整与局部重绘
- 为不同风格checkpoint匹配引导预设并做 XY 基准测试

## 场景标签

`图像生成` · 领域:内容生成

## 证据(README 行号)

> L3: **All-in-one model steering, whole-canvas Hybrid Highres Fix, Interactive Regional Prompter Studio, Right-Click Krit
> L4: Supports **SDXL / Illustrious / NoobAI / Pony / Photoreal** (EPS & V-Prediction + ZSNR) and **Flow-Matching DiTs** (

## 星数曲线

```mermaid
xychart-beta
    title "thehydra1/Ultimate-refiner 星数(近 4 点)"
    x-axis ["2026-12-21", "2026-12-27", "2026-12-28", "2027-01-02"]
    y-axis "stars" 9 --> 13
    line [10, 11, 12, 12]
```

2026-12-21 10 → 2027-01-02 12（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-22 · 置信度 mid · 依据 README sha `b72449d415fb` · [字段定义](../../DATASET.md)*
