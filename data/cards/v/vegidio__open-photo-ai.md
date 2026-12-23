# vegidio/open-photo-ai

⭐ 334 · Rust · AGPL-3.0 · 推送 2026-12-07 · [GitHub](https://github.com/vegidio/open-photo-ai) · 个人维护

**面向摄影爱好者的开源 AI 照片增强编辑器（GUI+CLI）**

自称 Topaz Photo AI 的开源替代品，提供 GUI 与 CLI 两种使用方式，对照片执行自动/手动增强后导出。内置多组以城市命名的开源 AI 模型，覆盖物体移除、降噪、面部恢复、上色、光线调整、白平衡、锐化与放大；模型托管于作者 Hugging Face 仓库。支持 Windows/macOS/Linux，无 GPU 时回退 CPU（速度更慢），Windows/Linux 上可用 CUDA+TensorRT 加速；Osaka 放大模型另有更高内存与显存要求。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `viral` | AGPL-3.0 |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | `gpu-8g` | |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 提供 GUI 与 CLI 两种照片增强方式，CLI 支持质量档位参数
- 内置物体移除、降噪、面部恢复、上色、光线、白平衡、锐化、放大八类增强模型
- 无 GPU 可回退 CPU 运行，Windows/Linux 支持 CUDA 与 TensorRT 加速
- 模型经改编转换并托管于 Hugging Face（vegidio/open-photo-ai）

## 适用场景

- 批量给旧照片降噪、上色或放大后导出
- 移除照片中不需要的人物或物体
- 修复对焦模糊或手抖导致的照片
- 校正室内灯光或混色光源造成的偏色

## 场景标签

`图像视频处理` · 领域:感知与多模态

## 证据(README 行号)

> L5:  Open Photo AI is an open source alternative to the popular photo AI editor.
> L15: That is why I created this project: an open-source alternative to Topaz Photo AI. It may never match the same level
> L49: There are two ways to use **Open Photo AI**: using the GUI or the CLI.

## 星数曲线

```mermaid
xychart-beta
    title "vegidio/open-photo-ai 星数(近 23 点)"
    x-axis ["2026-11-24", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-12-02", "2026-12-03", "2026-12-05", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23"]
    y-axis "stars" 238 --> 342
    line [246, 247, 251, 253, 254, 255, 256, 257, 258, 261, 266, 301, 304, 312, 316, 319, 320, 323, 325, 330, 331, 332, 334]
```

2026-11-24 246 → 2026-12-23 334（+88）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-09 · 置信度 high · 依据 README sha `c6eaa38a92ad` · [字段定义](../../DATASET.md)*
