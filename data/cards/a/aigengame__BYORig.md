# aigengame/BYORig

⭐ 21 · Python · MIT · 推送 2026-12-22 · [GitHub](https://github.com/aigengame/BYORig) · [官网](https://aigengame.xyz/byorig/) · 个人维护 · 中文 README

**从多视图 2D 图生成游戏可用的 3D 资产与绑定流水线**

BYORig 是一条五阶段模块化流水线，将多视图 2D 概念图转为可用于游戏引擎的 3D 资产：Stage 1 用 ImageGen 生成去光影正交四视图，Stage 2 用纯 Python 切分并做 Gate-1 审计，Stage 3 经 ComfyUI 的 Pixal3D + TRELLIS.2 生成高模几何与 PBR 贴图，Stage 4 做四边面重拓扑、UV、PBR 烘焙，Stage 5 构建 64 骨 Pure-LBS 双层绑定并通过 Gate-3A/3B 校验，输出解耦的 glTF 2.0 资产与 rig_profile.json。支持人形、四足生物、服装与道具，需 Blender 5.2 LTS 与 Python 3.10–3.12，可在 Colab G4/L4 运行。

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

- 五阶段解耦流水线，各阶段以显式文件契约（.png/.json/.glb/.blend）连接
- 默认 3D 生成栈为 ComfyUI 的 Pixal3D + TRELLIS.2 + BiRefNet，可换 Hunyuan3D-2/2.1、TripoSG、Meshy 等
- 参数化纯四边面双足/手部/四足基础笼与 Pure-LBS 双层绑定（DEF + CTRL/MCH）
- 量化质量门（Gate-1→Gate-3B）与 rig_profile.json 输出契约

## 适用场景

- 从角色概念图生成可直接导入 Godot/Unity/Unreal 的绑定模型
- 为游戏批量制作武器、道具等标准化 3D 资产
- 给四足生物做重拓扑与四足骨骼绑定

## 场景标签

 · 领域:游戏开发/3D 内容生成

## 证据(README 行号)

> L21: **BYORig** (**B**uild **Y**our **O**wn **Rig**) is the geometry & rigging sister pipeline to **BYOMocap** (**B**uil
> L58:  - **Default stack**: ComfyUI native **Pixal3D Multi-View + TRELLIS.2 + BiRefNet** driven by a declarative JSON `As

## 星数曲线

```mermaid
xychart-beta
    title "aigengame/BYORig 星数(近 10 点)"
    x-axis ["2026-12-12", "2026-12-19", "2026-12-20", "2026-12-22", "2026-12-23", "2026-12-27", "2026-12-30", "2026-12-31", "2027-01-01", "2027-01-02"]
    y-axis "stars" 2 --> 20
    line [3, 4, 9, 14, 15, 16, 17, 18, 19, 19]
```

2026-12-12 3 → 2027-01-02 19（+16）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-29 · 置信度 high · 依据 README sha `ea2bd1a85637` · [字段定义](../../DATASET.md)*
