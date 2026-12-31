# a-und-b/ComfyUI_IC-Light-v2_fal

⭐ 44 · Python · MIT · 推送 2026-12-25 · [GitHub](https://github.com/a-und-b/ComfyUI_IC-Light-v2_fal) · 个人维护

**ComfyUI 节点：经 fal.ai API 调用 IC-Light V2 重新打光照片**

Custom node for ComfyUI that integrates lllyasviel's IC-Light V2 model into workflows via the fal.ai API：发送图片（及可选 mask）到 fal.ai，按 prompt 描述的光线与背景重新给主体打光，返回 ComfyUI 图像。参数含光源方向（initial_latent）、负向提示、局部重光照 mask、高分辨率二次处理（enable_hr_fix）、单次 1–4 张变体等。本地运行 IC-Light V2 需大 GPU；本节点走云端 API，每次调用按 fal.ai 计费。依赖 fal-client、requests、pillow，MIT 许可。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 单节点接入 fal.ai 的 IC-Light V2 重光照与背景替换
- initial_latent 控制光源方向，可选 mask 局部重光照
- enable_hr_fix 高分辨率二次处理与 1–4 张批量生成
- ComfyUI Manager / comfy-cli / git clone 三种安装方式

## 适用场景

- 抠出的主体贴到新背景后按场景描述重新打光
- 按文字描述生成特定光线氛围的产品/人物图
- 只需局部重光照时用 mask 指定区域

## 场景标签

`图像生成` · 领域:内容生成

## 证据(README 行号)

> L11: AB IC-Light V2: Describe the light and the place, get your subject relit to match. Runs on fal.ai.
> L14: A cut-out subject pasted onto a new background never looks right: the light on the subject comes from somewhere els

## 星数曲线

```mermaid
xychart-beta
    title "a-und-b/ComfyUI_IC-Light-v2_fal 星数(近 2 点)"
    x-axis ["2026-12-01", "2026-12-31"]
    y-axis "stars" 43 --> 45
    line [44, 44]
```

2026-12-01 44 → 2026-12-31 44（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 high · 依据 README sha `80cafe375991` · [字段定义](../../DATASET.md)*
