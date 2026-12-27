# loumalouomega/meshioplusplus

⭐ 26 · C++ · MIT · 推送 2026-12-26 · [GitHub](https://github.com/loumalouomega/meshioplusplus) · [官网](https://loumalouomega.github.io/meshioplusplus/) · 个人维护

**为工程师提供多格式网格文件读写与转换的 C++ 库**

C++ 网格 I/O 库，支持读取和写入大量非结构网格格式并在它们之间转换，覆盖有限元求解器（Abaqus、CalculiX、Code_Aster）、CFD（OpenFOAM、LS-DYNA、Fluent）、CAD（STEP、IGES、glTF）与点云（LAS、PCD、XYZ）等文件。通过 PyPI 与 npm 分发，提供 Python、C、Fortran、Julia、R、WASM 等多语言绑定和命令行 convert 工具，并内置 MCP server 暴露网格操作工具；厂商专属格式提供 contrib/ 脚本经厂商 Python 运行时转换。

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

- 读取/写入上百种网格格式并互相转换（Abaqus、Gmsh、VTK、Exodus、XDMF 等）
- 提供 Python、C、Fortran、Julia、R、WASM 等多语言绑定与 CLI
- 内置 MCP server 暴露 sets_data 等网格操作工具
- Exodus/XDMF 时间序列写入与 pipeline v2（Merge/Interpolate/Split/Partition）

## 适用场景

- 在有限元与 CFD 软件之间转换网格文件
- 批处理仿真结果文件的时间序列数据
- 通过 MCP 让 AI 代理调用网格转换工具
- 点云数据的读取与格式转换

## 场景标签

 · 领域:工程仿真/科学计算工具

## 证据(README 行号)

> L13: There are various mesh formats available for representing unstructured meshes. meshio++ can read and write all of t
> L17: Region-backed point/cell sets now convert to and from scalar integer data in the native core, C/Fortran/Julia/R/WAS
> L6: [![C++][c++-image]][c++standard] Python C Fortran Julia R Octave Rust WebAssembly TypeScript Spack Blender

## 星数曲线

```mermaid
xychart-beta
    title "loumalouomega/meshioplusplus 星数(近 5 点)"
    x-axis ["2026-11-28", "2026-12-02", "2026-12-17", "2026-12-24", "2026-12-27"]
    y-axis "stars" 22 --> 27
    line [23, 24, 25, 26, 26]
```

2026-11-28 23 → 2026-12-27 26（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 mid · 依据 README sha `fa6a8a144d56` · [字段定义](../../DATASET.md)*
