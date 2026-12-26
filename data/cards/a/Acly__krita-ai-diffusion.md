# Acly/krita-ai-diffusion

⭐ 11,105 · Python · GPL-3.0 · 推送 2026-12-22 · [GitHub](https://github.com/Acly/krita-ai-diffusion) · [官网](https://www.interstice.cloud) · 个人维护

**Krita 插件：在绘画流程中生成/修补 AI 图像**

为 Krita 提供生成式 AI 图像能力的插件，核心定位是精度控制与工作流融合：通过选区限定生成范围、按强度润色已有内容、以参考图/草图/线稿/深度图引导生成，支持局部重绘（inpaint）与扩展（outpaint）。功能涵盖实时绘画、放大到 4k/8k、ControlNet、IP-Adapter、图层分区描述、任务队列与历史记录。后端使用 ComfyUI，可本地运行（自带模型与预设，需 6GB+ VRAM 显卡）或连接云生成。通过 Krita 的脚本导入功能安装 ZIP 包。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `viral` | GPL-3.0 |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | `gpu-8g` | |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 选区限定生成与图层分区文本描述的精度控制
- 实时绘画（Live Painting）即时反馈画布内容
- ControlNet/IP-Adapter 引导与 4k/8k 放大
- 本地运行自有模型，也可使用云生成

## 适用场景

- 在 Krita 绘画中用选区做生成式填充、添加或移除物体
- 将草图/线稿/深度图作为控制条件迭代细化画面
- 对照片进行局部重绘或扩展画布内容
- 用参考图迁移风格与构图

## 场景标签

`图像生成` · 领域:内容生成

## 证据(README 行号)

> L5: This is a plugin to use generative AI in image painting and editing workflows
> L10: * **Precision and Control.** Creating entire images from text can be unpredictable.
> L26: * **Inpainting**: Use selections for generative fill, expand, to add or remove objects
> L80: The plugin uses ComfyUI as backend.

## 星数曲线

```mermaid
xychart-beta
    title "Acly/krita-ai-diffusion 星数(近 26 点)"
    x-axis ["2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26"]
    y-axis "stars" 10943 --> 11119
    line [10957, 10963, 10964, 10968, 10973, 10983, 10987, 10990, 10994, 10993, 11001, 11009, 11014, 11024, 11027, 11035, 11039, 11052, 11055, 11062, 11071, 11082, 11086, 11097, 11101, 11105]
```

2026-11-27 10,957 → 2026-12-26 11,105（+148）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-15 · 置信度 high · 依据 README sha `10d76bb30db3` · [字段定义](../../DATASET.md)*
