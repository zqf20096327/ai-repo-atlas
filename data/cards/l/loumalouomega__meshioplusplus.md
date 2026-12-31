# loumalouomega/meshioplusplus

⭐ 26 · C++ · MIT · 推送 2026-12-30 · [GitHub](https://github.com/loumalouomega/meshioplusplus) · [官网](https://loumalouomega.github.io/meshioplusplus/) · 个人维护

**为工程/科学计算用户提供多格式网格文件读写转换的 C++ 库**

以 C++ 为核心并提供 Python/C/Fortran/Julia/R/WASM 绑定的网格 I/O 库，支持读取、写入并在数十种非结构化网格格式间转换，覆盖 Abaqus、Gmsh、VTK 系列、LS-DYNA、Exodus、XDMF 等，含时间序列、命名区域与集合/数据转换；提供 CLI convert 命令与 MCP server 工具。厂商私有结果文件（如 Abaqus .odb）通过 contrib/ 下在厂商 Python 运行时执行的脚本间接读取。安装途径包括 PyPI 与二进制。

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

- 读取/写入/互转数十种网格格式（Abaqus、Gmsh、VTK/VTU、Exodus、XDMF、LS-DYNA 等）
- 提供 Python/C/Fortran/Julia/R/WASM 多语言绑定与 CLI
- 暴露 MCP server 工具（如 sets_data）供外部调用
- 厂商格式（.odb/.t16 等）经 contrib/ 脚本在厂商运行时内导出

## 适用场景

- 在有限元前后处理之间批量转换网格文件
- 读取仿真结果并转为通用 VTK/XDMF 格式做可视化
- 通过命令行做格式转换脚本化流水线

## 场景标签

 · 领域:工程仿真/科学计算基础库

## 证据(README 行号)

> L1: meshio++
> L13: There are various mesh formats available for representing unstructured meshes. meshio++ can read and write all of t
> L17: Region-backed point/cell sets now convert to and from scalar integer data in the native core, C/Fortran/Julia/R/WAS

## 星数曲线

```mermaid
xychart-beta
    title "loumalouomega/meshioplusplus 星数(近 5 点)"
    x-axis ["2026-12-01", "2026-12-02", "2026-12-17", "2026-12-24", "2026-12-31"]
    y-axis "stars" 22 --> 27
    line [23, 24, 25, 26, 26]
```

2026-12-01 23 → 2026-12-31 26（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-29 · 置信度 mid · 依据 README sha `6df821624177` · [字段定义](../../DATASET.md)*
