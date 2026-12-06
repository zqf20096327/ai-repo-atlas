# vegidio/open-photo-ai

⭐ 258 · Rust · AGPL-3.0 · 推送 2026-12-05 · [GitHub](https://github.com/vegidio/open-photo-ai) · 个人维护

**面向摄影用户的开源 AI 照片增强编辑器**

自称 Topaz Photo AI 的开源替代品，提供 GUI 与 CLI 两种方式对照片运行 AI 增强：去噪、面部修复、上色、光照调整、白平衡、锐化、放大，每类含多个可切换的模型（如去噪 Stockholm/Gothenburg/Malmö、放大 Tokyo/Kyoto/Saitama/Osaka），支持 Autopilot 自动分析建议增强。模型来自开源并转换托管于 Hugging Face。提供 Windows/macOS/Linux 安装脚本，macOS 仅支持 Apple Silicon，Osaka 模型另有更高内存与显存要求。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `viral` | AGPL-3.0 |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | `gpu-8g` | |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | `idea` | |

## 能力要点

- 7 类增强能力，20+ 个按场景区分的模型
- GUI（含 Autopilot 自动分析）与 CLI 两种使用方式
- 无 GPU 时回退 CPU 运行，Windows/Linux 支持 CUDA/TensorRT 加速
- 模型经转换后托管于 Hugging Face 仓库 vegidio/open-photo-ai

## 适用场景

- 低光/高 ISO 照片的传感器噪声去除
- 黑白老照片批量上色
- 模糊、失焦照片的锐化与面部细节恢复
- 插画或线稿的无损放大导出

## 场景标签

`图像视频处理` · 领域:感知与多模态

## 证据(README 行号)

> L5:  Open Photo AI is an open source alternative to the popular photo AI editor.
> L49: There are two ways to use **Open Photo AI**: using the GUI or the CLI.
> L110: All enhancements available here come from open-source AI models that were adapted and converted to work on this pr

## 星数曲线

```mermaid
xychart-beta
    title "vegidio/open-photo-ai 星数(近 20 点)"
    x-axis ["2026-11-06", "2026-11-08", "2026-11-10", "2026-11-11", "2026-11-14", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-21", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-12-02", "2026-12-03", "2026-12-05", "2026-12-06"]
    y-axis "stars" 216 --> 261
    line [219, 232, 233, 234, 235, 238, 239, 240, 243, 245, 246, 247, 251, 253, 254, 255, 256, 257, 258, 258]
```

2026-11-06 219 → 2026-12-06 258（+39）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-06 · 置信度 high · 依据 README sha `393a97cede2a` · [字段定义](../../DATASET.md)*
