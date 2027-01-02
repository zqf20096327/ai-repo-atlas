# bentay85/ComfyUI-3DPrintNodes

⭐ 7 · Python · MIT · 推送 2026-12-27 · [GitHub](https://github.com/bentay85/ComfyUI-3DPrintNodes) · [官网](https://printpromptplay.com/2026/12/25/image-to-3d-workflow.html) · 个人维护

**把 AI 生成的 3D 网格修整为可打印模型的 ComfyUI 节点集**

一组 ComfyUI 自定义节点，提供网格水密修复（基于 PyMeshFix 填洞与坏边删除）、按原生分辨率裁剪、OBJ/STL 导出等功能；OBJ 导出可将纹理量化为逐面配色并写入 .mtl，映射到打印机耗材颜色，并处理 Y-up 到 Z-up 轴旋转与尺寸缩放。附带一条 Pixal3D → Direct3D-V3 → UltraTex 的图生三维工作流 JSON。安装需在 ComfyUI 环境内 git clone 并 pip/uv 安装 requirements；MIT 许可，仅覆盖代码，工作流所用模型有各自许可。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- Clean Mesh 节点将网格修复为水密可切片状态
- OBJ 导出支持颜色量化、耗材映射与颜色细节分割
- 提供从单张图像到带纹理水密网格的完整工作流 JSON
- STL 导出无需额外库，仅几何输出

## 适用场景

- 把 AI 生成的三维模型修整后送入切片器打印
- 多色打印时将纹理映射为有限的耗材颜色
- 批量处理图像裁剪并复用于多个生成模型

## 场景标签

 · 领域:3D打印/生成式工作流工具

## 证据(README 行号)

> L3: Custom nodes for taking generated meshes to a 3D print slicer.
> L13: `workflows/pixal3d-direct3d-ultratex.json` takes one image to a textured, watertight mesh: background removal -> Cr

## 星数曲线

```mermaid
xychart-beta
    title "bentay85/ComfyUI-3DPrintNodes 星数(近 6 点)"
    x-axis ["2026-12-14", "2026-12-15", "2026-12-18", "2026-12-19", "2026-12-21", "2027-01-02"]
    y-axis "stars" 2 --> 8
    line [3, 4, 5, 6, 7, 7]
```

2026-12-14 3 → 2027-01-02 7（+4）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-14 · 置信度 mid · 依据 README sha `befff4c04131` · [字段定义](../../DATASET.md)*
