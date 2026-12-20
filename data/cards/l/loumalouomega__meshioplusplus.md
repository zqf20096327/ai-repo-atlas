# loumalouomega/meshioplusplus

⭐ 25 · C++ · MIT · 推送 2026-12-19 · [GitHub](https://github.com/loumalouomega/meshioplusplus) · [官网](https://loumalouomega.github.io/meshioplusplus/) · 个人维护

**给 CAE/科学计算用户的网格文件多格式读写与转换 C++ 库**

meshio++ 是用于非结构网格文件输入/输出与互相转换的 C++ 库，声称覆盖数十种网格格式（Abaqus、Gmsh、VTK/VTU、XDMF、Exodus、LS-DYNA、Nastran、CGNS 等），并通过 Python、C、Fortran、Julia、R、WASM 等多语言绑定暴露接口；含命令行 convert 工具、pipeline schema（v1/v2，含 Merge/Interpolate/Split/Partition）、Exodus/XDMF 时间序列读写，以及 MCP server 形式的工具暴露。厂商专有结果文件（如 .odb、.t16）通过 contrib/ 下的 vendor-runtime 脚本间接读取。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 读写并互转数十种网格格式（Abaqus、Gmsh、VTK、XDMF、Exodus、LS-DYNA 等）
- 提供 Python/C/Fortran/Julia/R/Octave/Rust/WASM/TypeScript 多语言绑定
- pipeline schema v2 支持 Merge/Interpolate/Split/Partition 等文件级操作
- 提供 MCP server（mcp-tools）将功能以工具形式暴露

## 适用场景

- 有限元/CFD 前后处理中在不同求解器网格格式间转换
- 深度学习数据管线中读取 CAE 网格样本（如 PhysicsNeMo/DoMINO 布局）
- 批量处理点云与医学影像表面网格（LAS、GIFTI、FreeSurfer）

## 场景标签

 · 领域:科学计算/工程仿真

## 证据(README 行号)

> L2:  I/O for mesh files.
> L13: There are various mesh formats available for representing unstructured meshes. meshio++ can read and write all of t
> L6: [![C++][c++-image]][c++standard] Python C Fortran Julia R Octave Rust WebAssembly TypeScript Spack Blender

## 星数曲线

```mermaid
xychart-beta
    title "loumalouomega/meshioplusplus 星数(近 5 点)"
    x-axis ["2026-11-21", "2026-11-26", "2026-12-02", "2026-12-17", "2026-12-20"]
    y-axis "stars" 22 --> 26
    line [24, 23, 24, 25, 25]
```

2026-11-21 24 → 2026-12-20 25（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 mid · 依据 README sha `400a1ed48391` · [字段定义](../../DATASET.md)*
