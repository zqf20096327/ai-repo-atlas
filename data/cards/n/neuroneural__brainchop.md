# neuroneural/brainchop

⭐ 676 · JavaScript · MIT · 推送 2026-12-24 · [GitHub](https://github.com/neuroneural/brainchop) · [官网](https://brainchop.org) · 组织维护

**浏览器内隐私优先的 3D MRI 脑分割与颅骨剥离工具**

BrainChop 在用户设备上完全本地运行 3D MeshNet 体积分割：核心引擎 @brainchop/core 提供 WebGPU V4、WebGL2 回退与多线程 WebAssembly CPU 回退三种计算后端，配合 NiiVue 渲染多平面与 3D 视图，扫描数据不出设备、不加载客户端分析脚本。提供多个模型（颅骨剥离、18 类皮层下与组织分割、104 区 Desikan-Killiany 分割、GM/WM/CSF 部分体积估计）。面向神经影像研究者与教育用户，声明仅限研究教育用途、未作为医疗器械获批临床诊断。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- WebGPU/WebGL2/CPU WASM 三级计算后端自动回退
- 多模型：颅骨剥离、18 类分割、104 区脑区图谱、组织部分体积估计
- 模态无关的颅骨剥离支持 T1/T2/FLAIR/DWI/CT/PET 等模态
- 数据全程不出设备，零客户端分析脚本

## 适用场景

- 不上传数据的浏览器内 MRI 脑分割与颅骨剥离
- 神经影像教学演示脑区分割结果
- 复现已发表模型（MindGrab）的分割结果

## 场景标签

 · 领域:医学影像/神经影像

## 证据(README 行号)

> L7:  Local, privacy-first 3D MRI brain segmentation and skull stripping in the browser.
> L17: BrainChop runs 3D MeshNet volumetric segmentation entirely on the user's device via `@brainchop/core` (pure-JS WebG

## 星数曲线

```mermaid
xychart-beta
    title "neuroneural/brainchop 星数(近 14 点)"
    x-axis ["2026-11-25", "2026-11-26", "2026-11-27", "2026-11-30", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-09", "2026-12-12", "2026-12-16", "2026-12-18", "2026-12-22", "2026-12-23", "2026-12-24"]
    y-axis "stars" 645 --> 678
    line [647, 648, 660, 659, 660, 663, 666, 672, 673, 674, 672, 674, 675, 676]
```

2026-11-25 647 → 2026-12-24 676（+29）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-22 · 置信度 high · 依据 README sha `eee38bfbfda5` · [字段定义](../../DATASET.md)*
