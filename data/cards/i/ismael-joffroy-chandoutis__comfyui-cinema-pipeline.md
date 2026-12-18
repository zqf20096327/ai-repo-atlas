# ismael-joffroy-chandoutis/comfyui-cinema-pipeline

⭐ 10 · Python · NOASSERTION · 推送 2026-09-09 · [GitHub](https://github.com/ismael-joffroy-chandoutis/comfyui-cinema-pipeline) · 个人维护

**给电影制作者的 ComfyUI 生成式影像流水线文档与工作流模板**

由电影导演整理的 ComfyUI 电影制作参考仓库：以文档与工作流模板为主，收录 70+ 按类别组织的 ComfyUI 工作流（视频生成、VFX、风格迁移等），记录 Blender 几何数据经 ControlNet 传入 ComfyUI 的时序一致性方案、本地/云端 GPU 混合编排、NLE（DaVinci Resolve、Premiere、FCP）集成与移动端访问方式，并对各工具给出稳定性评分。提供 7 个带 VRAM 估算的工作流模板（.meta.json sidecar）与 MCP server 的 Quick Start。许可证为 PolyForm Noncommercial，仅限非商业用途。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-knowledge` | 知识聚合/清单类 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 70+ 按类别组织的电影制作 ComfyUI 工作流目录
- 7 个工作流模板附带 .meta.json（默认值、约束、VRAM 估算）
- 通过 MCP 将 Claude Code 接入 ComfyUI 编排生成
- 工具稳定性评分表与'不可用'清单

## 适用场景

- 电影项目中用 Blender 深度数据保持生成画面逐帧一致
- 查找视频生成、上采样、补帧等 ComfyUI 工作流模板
- 搭建本地/云端混合 GPU 的生成工作流
- 将 ComfyUI 输出接入 DaVinci Resolve 等剪辑软件

## 场景标签

`图像生成` `视频生成` `精选清单` · 领域:内容生成

## 证据(README 行号)

> L13: This repo documents what works, what doesn't, and how to wire it all together for a real production.
> L56: |Cinema Workflows Catalog|70+ workflows organized by category (video gen, VFX, style transfer, etc.)|
> L63: |**Blender VSE + AI Workflow**|**Pallaidium, tin2tin ecosystem, ControlNet stills→video, FCP roundtrip**|

## 星数曲线

```mermaid
xychart-beta
    title "ismael-joffroy-chandoutis/comfyui-cinema-pipeline 星数(近 2 点)"
    x-axis ["2026-12-14", "2026-12-18"]
    y-axis "stars" 9 --> 11
    line [10, 10]
```

2026-12-14 10 → 2026-12-18 10（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-13 · 置信度 high · 依据 README sha `213d40a83c15` · [字段定义](../../DATASET.md)*
