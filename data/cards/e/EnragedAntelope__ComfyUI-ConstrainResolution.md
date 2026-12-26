# EnragedAntelope/ComfyUI-ConstrainResolution

⭐ 13 · Python · MIT · 推送 2026-12-24 · [GitHub](https://github.com/EnragedAntelope/ComfyUI-ConstrainResolution) · 个人维护

**ComfyUI 图像尺寸约束节点：按模型分辨率规则缩放裁剪图像**

面向 ComfyUI 工作流的单一节点：将任意图像缩放至最小/最大分辨率范围内，并保证宽高可被 2/8/16/32/64 整除，通过少量裁剪保持宽高比，为图生图与图生视频工作流提供符合尺寸要求的输入。提供 lanczos/bicubic/bilinear 等插值选择、两种约束模式（优先最小分辨率/严格上限）、裁剪位置控制，输入参数可由其他节点接线传入。安装走 ComfyUI Manager 或 git clone，除 ComfyUI 本身（Python 3.10+）外无额外依赖。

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

- 一次施加最小/最大尺寸与整除规则，保证输出尺寸可预测
- 保持宽高比的智能裁剪，支持 center/top/bottom/left/right 裁剪位置
- 基于 ComfyUI v3 节点 API，输入可从其他节点接线
- 内置内存守卫（64 MP 上限）并对无效设置报明确错误

## 适用场景

- 为图生视频模型准备精确整除尺寸的输入图像
- 为扩散模型工作流设定 VRAM 硬上限分辨率
- 人像出图时保留头部区域的裁剪预处理

## 场景标签

`图像生成` `图像视频处理` · 领域:内容生成

## 证据(README 行号)

> L3: A ComfyUI node that resizes any image to fit your model's resolution rules: a minimum size, a maximum size, and dime
> L74: - Built on the ComfyUI v3 node API (`comfy_api.latest`).

## 星数曲线

```mermaid
xychart-beta
    title "EnragedAntelope/ComfyUI-ConstrainResolution 星数(近 2 点)"
    x-axis ["2026-12-25", "2026-12-26"]
    y-axis "stars" 12 --> 14
    line [13, 13]
```

2026-12-25 13 → 2026-12-26 13（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-24 · 置信度 high · 依据 README sha `b498cfb70345` · [字段定义](../../DATASET.md)*
