# aigengame/BYORig

⭐ 16 · Python · MIT · 推送 2026-12-22 · [GitHub](https://github.com/aigengame/BYORig) · [官网](https://aigengame.xyz/byorig/) · 个人维护 · 中文 README

**多视角 2D 图转游戏可用 3D 资产与绑定流水线**

面向游戏开发者的模块化 5 阶段流水线：从多视角 2D 概念图出发，经图像生成、多视角归一化、3D 与 PBR 纹理生成、四边面重拓扑与 UV 展开，到双层 Pure-LBS 绑定与 glTF 2.0 导出，各阶段通过显式文件契约解耦并设量化质量门（Gate-1 至 Gate-3B）。覆盖人形角色、四足生物、服装、武器与静态道具；默认 3D 生成栈为 ComfyUI 的 Pixal3D + TRELLIS.2 + BiRefNet，可替换为其他 3D 生成器。依赖 Blender 5.2 LTS 与 Python 3.10–3.12，支持 Colab G4/L4 运行。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 5 阶段解耦流水线，每阶段带量化诊断与 fail-closed 质量门
- 支持人形/四足/服装/武器/道具等全部 AssetRole 类别
- 默认 ComfyUI Pixal3D+TRELLIS.2 栈，可替换 Hunyuan3D-2、TripoSG、Meshy 等生成器
- 参数化纯四边面双足/手部/四足基础笼与 120f ROM_Test 验证

## 适用场景

- 从多视角概念图生成可直接接入 Godot/Unity/Unreal 的游戏角色资产
- 为四足生物批量生成带绑定的 3D 模型
- 为独立生成的武器道具做重拓扑与 PBR 贴图烘焙
- 在 Colab GPU 上运行图生 3D 流程

## 场景标签

`图像生成` `图像视频处理` · 领域:内容生成

## 证据(README 行号)

> L19: **BYORig** (**B**uild **Y**our **O**wn **Rig**) is the geometry & rigging sister pipeline to **BYOMocap** (**B**uil
> L56:  - **Default stack**: ComfyUI native **Pixal3D Multi-View + TRELLIS.2 + BiRefNet** driven by a declarative JSON `As

## 星数曲线

```mermaid
xychart-beta
    title "aigengame/BYORig 星数(近 7 点)"
    x-axis ["2026-12-12", "2026-12-19", "2026-12-20", "2026-12-22", "2026-12-23", "2026-12-27", "2026-12-28"]
    y-axis "stars" 2 --> 17
    line [3, 4, 9, 14, 15, 16, 16]
```

2026-12-12 3 → 2026-12-28 16（+13）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-11 · 置信度 high · 依据 README sha `54bc20a0addf` · [字段定义](../../DATASET.md)*
