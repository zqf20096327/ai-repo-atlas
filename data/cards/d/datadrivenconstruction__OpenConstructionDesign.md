# datadrivenconstruction/OpenConstructionDesign

⭐ 305 · Rust · AGPL-3.0 · 推送 2026-12-25 · [GitHub](https://github.com/datadrivenconstruction/OpenConstructionDesign) · [官网](https://openconstructiondesign.com) · 组织维护

**人机共用同一套工具的开源 CAD-BIM 编辑器，AI 修改需人工 Apply**

开源 CAD-BIM 编辑器，用户与 AI 通过同一份 144 工具目录操作同一 .ddc 项目文件；AI 生成的修改以预览草稿形式呈现，按下 Apply 前模型不变，且每次 Apply 后做完整性、碰撞与规则检查。支持 Windows/macOS/Linux 桌面安装包、浏览器（WebAssembly）版本与 ddc 命令行、Lua/Python 脚本与 MCP 服务（含无窗口 headless 模式）。格式上支持 IFC2X3/IFC4/IFC4.3 进出及 DWG/DXF/STEP/XLSX/BCF/IDS 等，并双向链接 OpenConstructionERP。提供 AGPL-3.0 许可；未经 AI 也可用 Lua 脚本或内置生成器建模。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `viral` | AGPL-3.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 用户与 AI/Agent 共用同一 144 工具目录，AI 修改以草稿预览、Apply 后生效
- IFC2X3/IFC4/IFC4.3 双向读写，另支持 DWG、DXF、STEP、XLSX、BCF、IDS 等格式
- 桌面安装包、浏览器 WebAssembly 版、ddc CLI、Lua/JSON/Python 脚本与 MCP server（含 headless）
- 每次 Apply 后自动完整性、碰撞与规则检查，支持版本分支与 3D 对比

## 适用场景

- 建筑师从一份模型出平面、剖面、图纸与 3D 视图
- 用自然语言描述需求生成墙体等构件草稿再人工确认
- 通过 MCP 让 agent 无头批量建模并导出 IFC/XLSX
- 施工估价方导出工程量与 XLSX 估算表并链接 ERP 定价

## 场景标签

 · 领域:建筑工程/CAD-BIM

## 证据(README 行号)

> L44: The examples folder has Lua scripts for `ddc`, the command-line tool in every download.
> L133: **Developers and agent authors.** A command line, Lua, Python and MCP on the same tools.
> L166: ### For AI agents (MCP)

## 星数曲线

```mermaid
xychart-beta
    title "datadrivenconstruction/OpenConstructionDesign 星数(近 27 点)"
    x-axis ["2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26"]
    y-axis "stars" 47 --> 328
    line [70, 72, 71, 73, 74, 85, 116, 125, 130, 138, 168, 201, 218, 223, 228, 233, 245, 249, 256, 259, 265, 270, 279, 286, 294, 301, 305]
```

2026-11-27 70 → 2026-12-26 305（+235）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-25 · 置信度 high · 依据 README sha `842bf59da91b` · [字段定义](../../DATASET.md)*
