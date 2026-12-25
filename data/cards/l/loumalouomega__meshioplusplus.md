# loumalouomega/meshioplusplus

⭐ 26 · C++ · MIT · 推送 2026-12-24 · [GitHub](https://github.com/loumalouomega/meshioplusplus) · [官网](https://loumalouomega.github.io/meshioplusplus/) · 个人维护

**面向仿真/CAD 工作流的 C++ 网格文件多格式读写转换库**

C++ 编写的非结构化网格 I/O 库，支持读取与写入 Abaqus、ANSYS、Gmsh、VTK/VTU、XDMF、 Exodus、LS-DYNA、glTF 等大量网格格式并相互转换。提供 Python、C、Fortran、Julia、R、Octave、Rust、WASM、TypeScript 等多语言绑定，含 CLI convert 工具、管道 schema、结构化 JSON 报告，并暴露 MCP server 工具供外部调用。通过 PyPI 与 npm 分发，Spack 安装可选；厂商私有格式经 contrib/ 脚本在厂商 Python 运行时中转换。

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

- 支持读写数十种网格格式并相互转换
- 提供 C/Fortran/Julia/R/WASM 等多语言绑定与 CLI
- 暴露 MCP server 工具与 sets/data 转换接口
- Exodus/XDMF 时间序列写入与管道 Merge/Interpolate/Partition 操作

## 适用场景

- 有限元与 CFD 仿真前后的网格格式转换
- 将 CAD/点云数据转为仿真求解器可读格式
- 在多语言工程中统一网格数据处理管道
- 通过 MCP 工具将网格转换接入外部工作流

## 场景标签

 · 领域:科学计算/工程仿真工具

## 证据(README 行号)

> L6: [![C++][c++-image]][c++standard] Python C Fortran Julia R Octave Rust WebAssembly TypeScript Spack Blender
> L13: There are various mesh formats available for representing unstructured meshes. meshio++ can read and write all of t
> L17: Region-backed point/cell sets now convert to and from scalar integer data in the native core, C/Fortran/Julia/R/WAS

## 星数曲线

```mermaid
xychart-beta
    title "loumalouomega/meshioplusplus 星数(近 5 点)"
    x-axis ["2026-11-26", "2026-12-02", "2026-12-17", "2026-12-24", "2026-12-25"]
    y-axis "stars" 22 --> 27
    line [23, 24, 25, 26, 26]
```

2026-11-26 23 → 2026-12-25 26（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-25 · 置信度 high · 依据 README sha `5769fa6210ac` · [字段定义](../../DATASET.md)*
