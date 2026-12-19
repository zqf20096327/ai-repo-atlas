# overflowofedge/ComfyUI-Qwen-Watermark

⭐ 28 · Python · MIT · 推送 2026-10-31 · [GitHub](https://github.com/overflowofedge/ComfyUI-Qwen-Watermark) · 个人维护 · 中文 README

**本机 ComfyUI 去水印工作流：识别水印/马赛克/贴纸并局部修复**

以 ComfyUI 自定义节点插件形式发布的去水印工作流，包含六个自定义节点：Qwen3-VL 在单次推理中扫描文字、半透明 Logo、马赛克、矩形色块与不规则贴纸，按类型选择矩形框或 SAM 生成遮罩，再交 Qwen Image 2.1 做局部修复；未被遮罩覆盖的像素逐像素保护，修复后自动复检残留并在需要时追加一次二采。安装依赖 ComfyUI Manager 的 Git URL 方式，模型权重需另行下载放置。提供 CLI 批处理脚本，支持失败续跑与调试输出。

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

- Qwen3-VL 一次推理完成通用扫描与 Logo 专项复核
- 按遮挡类型自动选择矩形框或 SAM 遮罩路径
- 残留复检机制最多追加一次局部修复
- 提供 CLI 批处理脚本与质量报告输出

## 适用场景

- 去除自有版权图片上的文字水印和 Logo
- 修复马赛克、色块遮挡或不规则贴纸覆盖的区域
- 批量处理目录下的图片并生成对比与质量报告

## 场景标签

`图像生成` `图像视频处理` · 领域:内容生成

## 证据(README 行号)

> L5: 一套在本机 ComfyUI 运行的去水印工作流：Qwen3-VL 会在一次推理中完成通用扫描和 Logo 专项复核，自动识别文字、半透明 Logo、马赛克、矩形色块和不规则贴纸，再按类型选择矩形框或 SAM，交给 Qwen Imag
> L86: 本仓库本身就是 ComfyUI 自定义节点插件。使用 ComfyUI Manager 的“Install via Git URL”粘贴本仓库地址即可；也可以直接克隆到 `ComfyUI/custom_nodes`：

## 星数曲线

```mermaid
xychart-beta
    title "overflowofedge/ComfyUI-Qwen-Watermark 星数(近 4 点)"
    x-axis ["2026-11-20", "2026-11-21", "2026-12-14", "2026-12-19"]
    y-axis "stars" 25 --> 29
    line [26, 27, 28, 28]
```

2026-11-20 26 → 2026-12-19 28（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 mid · 依据 README sha `039b8ba8748b` · [字段定义](../../DATASET.md)*
