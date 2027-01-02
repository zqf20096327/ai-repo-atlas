# loumalouomega/meshioplusplus

⭐ 26 · C++ · MIT · 推送 2027-01-01 · [GitHub](https://github.com/loumalouomega/meshioplusplus) · [官网](https://loumalouomega.github.io/meshioplusplus/) · 个人维护

**读写与转换众多非结构化网格文件格式的 C++ 库**

面向非结构化网格文件的输入输出库，支持读取和写入大量网格格式并在其间平滑转换（Abaqus、Gmsh、Exodus、XDMF、VTK 系列、LS-DYNA、STEP 等）。提供 C++ 核心，并带有 Python、C、Fortran、Julia、R、Octave、Rust、WebAssembly、TypeScript 等语言绑定及 CLI 与 MCP 工具。部分厂商专有格式（如 Abaqus .odb）通过 contrib/ 脚本依赖厂商自有 Python 运行时读取。可通过 PyPI 安装，也支持源码编译。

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

- 读取与写入大量网格格式并平滑互转（Abaqus/Gmsh/Exodus/XDMF/VTK/STEP 等）
- 多语言绑定：Python、C、Fortran、Julia、R、Octave、Rust、WASM、TypeScript
- 提供 MCP 工具（如 sets_data）与原生 CLI convert
- Exodus/XDMF 时间序列写入与 pipeline v2（Merge/Interpolate/Split/Partition）

## 适用场景

- 在有限元与仿真软件的网格文件格式之间做批量转换
- 为深度学习数据管道读取 CAE 网格样本（如 .npz 布局）
- 通过 MCP 工具让支持 MCP 的客户端操作网格转换

## 场景标签

 · 领域:科学计算/网格数据处理

## 证据(README 行号)

> L13: There are various mesh formats available for representing unstructured meshes. meshio++ can read and write all of t
> L17: Region-backed point/cell sets now convert to and from scalar integer data in the native core, C/Fortran/Julia/R/WAS
> L6: [![C++][c++-image]][c++standard] Python C Fortran Julia R Octave Rust WebAssembly TypeScript Spack Blender

## 星数曲线

```mermaid
xychart-beta
    title "loumalouomega/meshioplusplus 星数(近 4 点)"
    x-axis ["2026-12-03", "2026-12-17", "2026-12-24", "2027-01-02"]
    y-axis "stars" 23 --> 27
    line [24, 25, 26, 26]
```

2026-12-03 24 → 2027-01-02 26（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-02 · 置信度 mid · 依据 README sha `4cb0b927790b` · [字段定义](../../DATASET.md)*
