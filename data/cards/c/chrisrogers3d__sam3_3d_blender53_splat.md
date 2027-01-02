# chrisrogers3d/sam3_3d_blender53_splat

⭐ 9 · Python · MIT · 推送 2026-12-29 · [GitHub](https://github.com/chrisrogers3d/sam3_3d_blender53_splat) · [官网](chrisrogers3d.graphics) · 个人维护

**Blender 插件：通过 ComfyUI 调 SAM3 对高斯 splat 做文本/点选分割**

面向 Blender 5.3+ 的插件，用 Meta AI 的 SAM3（经 ComfyUI 运行）对导入为点云对象的 Gaussian splat 做分割：支持正/负文本提示与三维空间点选、点击凸包补内部、实例拆分（每提示最多 100 个）、提取为带定位器与包围盒的独立对象，可导出 PLY（Unreal）或 USD（Isaac）。本插件仅为纯 Python+numpy，无需装 ComfyUI 自定义节点；但要求外部运行 Blender 5.3+ 与 ComfyUI 0.37+ 及 1.75 GB 的 SAM3.1 checkpoint，且 Blender 本身不能导出 splat。MIT 许可。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 正/负文本提示与 3D 点选两种分割方式，可组合精修
- 提取结果保留全部 splat 属性，附定位器与拟合包围盒
- 每提示最多识别 100 个实例，可按连通块拆分为独立对象
- 插件本体纯 Python+numpy，分割推理全部由 ComfyUI 内置节点完成

## 适用场景

- 从场地扫描的 splat 中移除车辆设备或单独取出资产
- 清理扫描内容：去掉路人、三脚架或汽车等干扰物
- 把分割出的物体转入 Isaac/Newton 做物理仿真

## 场景标签

`目标检测` · 领域:感知与多模态

## 证据(README 行号)

> L6: unstructured meshes, for generative characters, using Meta AI's SAM3 via ComfyUI (local or ComfyCloud could work). T
> L13: - segment by positive and negative text prompt or with just clicks on 3d splats
> L39: A Blender 5.3 addon that cuts a Gaussian splat into objects. Type what you want

## 星数曲线

```mermaid
xychart-beta
    title "chrisrogers3d/sam3_3d_blender53_splat 星数(近 4 点)"
    x-axis ["2026-12-28", "2026-12-30", "2027-01-01", "2027-01-02"]
    y-axis "stars" 4 --> 10
    line [5, 8, 9, 9]
```

2026-12-28 5 → 2027-01-02 9（+4）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 high · 依据 README sha `b0cfebacafe4` · [字段定义](../../DATASET.md)*
