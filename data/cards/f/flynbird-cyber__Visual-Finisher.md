# flynbird-cyber/Visual-Finisher

⭐ 10 · JavaScript · AGPL-3.0 · 推送 2026-12-31 · [GitHub](https://github.com/flynbird-cyber/Visual-Finisher) · [官网](https://www.reddit.com/user/FOR_000/) · 个人维护

**ComfyUI 扩展：恢复图库并对历史图像批量后处理与生成**

面向 ComfyUI 用户的免费开源扩展：在面板中恢复最多 20,000 张输出图像为图库（PNG/JPEG/WebP），支持对任意历史图像重跑工作流后处理阶段（Hires fix、Refiner、ADetailer、FreeU V2、Ultimate SD Upscale），提供前后对比、放大检查视图，以及从面板直接批量生成并显示进度。安装方式为 Release ZIP 解压或 git clone 到 custom_nodes 目录，重启 ComfyUI 即可使用，无需额外依赖包或模型。另设有面向机构管理大规模图像集合的企业/研究版（设计阶段）。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `viral` | AGPL-3.0 |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 恢复最多 20,000 张输出图像为可翻页浏览的图库，无需单独图库扩展
- 对历史图像重跑工作流后处理（Hires fix、ADetailer、FreeU V2 等）并前后对比
- 从面板设置 Batch Count/Batch Size 批量生成，支持停止与进度显示
- 提供缩放检查视图、右键保存/复制/图像信息等操作

## 适用场景

- 找回并查看 ComfyUI 生成过的历史图像
- 对过去的出图重新跑 Hires fix 或 ADetailer 等后处理
- 在面板里批量生成并对比原图与处理结果

## 场景标签

`图像生成` `图像视频处理` · 领域:内容生成

## 证据(README 行号)

> L3: Batch-generate images, restore your image gallery, and inspect, post-process, and save selected results with this fr
> L11: 1. **Install.** If you are updating, save any temporary results you want to keep before closing ComfyUI. Move only 
> L15: 5. **Post-process.** Select a thumbnail and click **✦ Run Post-Processing**. When it finishes, use **Before** and *

## 星数曲线

```mermaid
xychart-beta
    title "flynbird-cyber/Visual-Finisher 星数(近 6 点)"
    x-axis ["2026-12-05", "2026-12-17", "2026-12-18", "2026-12-31", "2027-01-01", "2027-01-02"]
    y-axis "stars" 5 --> 11
    line [6, 7, 8, 9, 10, 10]
```

2026-12-05 6 → 2027-01-02 10（+4）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-05 · 置信度 high · 依据 README sha `a04a4cc9b7fa` · [字段定义](../../DATASET.md)*
