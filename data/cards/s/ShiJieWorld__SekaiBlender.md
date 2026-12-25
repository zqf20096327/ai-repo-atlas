# ShiJieWorld/SekaiBlender

⭐ 27 · C++ · NOASSERTION · 推送 2026-11-29 · [GitHub](https://github.com/ShiJieWorld/SekaiBlender) · [官网](https://space.bilibili.com/3707009566247512) · 个人维护 · 中文 README

**面向 MMD 创作者的 Blender 源级分支，内置 PMX/VMD 工作流**

SekaiBlender 是 Blender 的源码级分支，以独立 Windows 应用发布（非插件，不覆盖已有 Blender 安装），面向 MMD 创作者提供原生 PMX 2.0 导入/导出、VMD 骨骼/表情/相机动画、CCD V8 IK 求解器、实时 Bullet 物理预览与确定性烘焙、EEVEE 视口与 AMD FSR 1.0 放大。提供预编译 Windows x64 包（解压即用），从源码构建为可选项，需 Visual Studio 2022 与 CMake，CUDA/OptiX 为可选 GPU 加速依赖。README 列出了多条已知限制（部分 morph 未映射、QDEF/SDEF 按线性混合蒙皮计算等）。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `high` | 编译与系统依赖俱全 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 原生 PMX 2.0 导入/导出，含 11 个主要段落的往返校验
- VMD 骨骼/表情/相机动画与贝塞尔插值，原生 CCD IK 求解器
- 实时 Bullet 物理预览、多模型同场景与 Action Bake
- AMD FSR 1.0 视口放大与中文默认 UI

## 适用场景

- 在 Blender 中直接导入、编辑并导出 PMX 模型
- 读取 VMD 动作与相机数据做 MMD 动画
- 对多模型场景做实时物理预览并烘焙为动画

## 场景标签

 · 领域:3D 图形/动画工具

## 证据(README 行号)

> L3:  MMD-native workflows for Blender.
> L17: > SekaiBlender is a source-level Blender branch for MMD creators. It is a standalone application, not an add-on, an
> L128: SekaiBlender is a GPL-compatible Blender branch. It inherits the GNU General Public License v2.0 or later.

## 星数曲线

```mermaid
xychart-beta
    title "ShiJieWorld/SekaiBlender 星数(近 6 点)"
    x-axis ["2026-11-26", "2026-11-27", "2026-11-29", "2026-12-10", "2026-12-23", "2026-12-25"]
    y-axis "stars" 22 --> 28
    line [23, 24, 25, 26, 27, 27]
```

2026-11-26 23 → 2026-12-25 27（+4）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 mid · 依据 README sha `07ac8289c992` · [字段定义](../../DATASET.md)*
