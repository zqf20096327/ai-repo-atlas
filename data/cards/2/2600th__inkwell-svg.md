# 2600th/inkwell-svg

⭐ 7 · Python · MIT · 推送 2026-12-09 · [GitHub](https://github.com/2600th/inkwell-svg) · 个人维护

**本地运行 baidu/Unlimited-SVG 模型把图像重绘为可编辑 SVG 的工作室**

Inkwell 是围绕百度开源模型 baidu/Unlimited-SVG 构建的本地图像转 SVG 工具：拖入图像后模型流式输出逐笔绘制的 SVG，支持 logo、图标、平面图、CAD 图纸、插画与照片四种模式，可自动建议模式；平面图分块追踪并逐块校验，失败轨迹自动升温重试。支持导出 SVG/优化 SVG/PNG、前后对比视图与批量队列。默认用自带 CUDA 快速解码器（与 HF generate 输出位一致），也可切换 vLLM 后端或 CPU（约 5 tok/s，需约 26 GB 内存）。MIT 许可，声明为独立工具、非百度产品。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | `cpu-ok` | |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 四模式图像转 SVG，带模式自动建议
- 平面图分块追踪，逐块校验并重绘
- 自带快速解码器：CUDA graphs，约 12× 于 HF generate 且位一致
- 支持 vLLM 后端与无 GPU 的 CPU 回退

## 适用场景

- 把 logo 和图标重绘为可编辑 SVG
- 将平面图/技术图纸矢量化后进 CAD 流程
- 离线环境本地批量转换插画图片

## 场景标签

`图像生成` · 领域:内容生成

## 证据(README 行号)

> L3: **Drop in an image and watch it redraw itself as clean, editable SVG on your own GPU.**
> L5: A local studio for the open model baidu/Unlimited-SVG. Nothing leaves your machine.
> L18: - **Four modes:** Exact, Plan / CAD, Illustration and Photo, each tuned to the model card.

## 星数曲线

```mermaid
xychart-beta
    title "2600th/inkwell-svg 星数(近 5 点)"
    x-axis ["2026-12-17", "2026-12-18", "2026-12-22", "2026-12-30", "2027-01-02"]
    y-axis "stars" 2 --> 8
    line [3, 5, 6, 7, 7]
```

2026-12-17 3 → 2027-01-02 7（+4）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-16 · 置信度 high · 依据 README sha `4e9544d95afb` · [字段定义](../../DATASET.md)*
