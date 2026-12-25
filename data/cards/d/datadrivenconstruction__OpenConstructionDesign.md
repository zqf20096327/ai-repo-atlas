# datadrivenconstruction/OpenConstructionDesign

⭐ 301 · Rust · AGPL-3.0 · 推送 2026-12-24 · [GitHub](https://github.com/datadrivenconstruction/OpenConstructionDesign) · [官网](https://openconstructiondesign.com) · 组织维护

**面向建筑师工程师的开源 CAD-BIM 编辑器，AI 与人共用同一套建模工具**

用 Rust 编写、自带几何内核的开源 CAD-BIM 编辑器，支持 Windows/macOS/Linux 安装包、浏览器 WebAssembly 版与 ddc 命令行工具。人手绘制与 AI 描述走同一套 144 个工具：AI 修改以预览形式呈现，按 Apply 才写入模型，单步撤销。提供 IFC 导入导出、PDF 图纸、XLSX 估算表、碰撞与规则检查、Lua/Python/MCP 接口，并可链接 OpenConstructionERP。内置生成器可在无 AI 情况下从 brief 生成初稿；macOS 与 Linux ARM 版为 CI 构建且未经实测，下载未签名。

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

- AI 与用户共用 144 个工具，AI 修改以预览+Apply 流程写入模型
- IFC 导入导出、PDF 图纸、XLSX 估算表输出
- ddc 命令行、Lua 脚本、Python 包与 MCP 服务器（本地端口+令牌）四种接入方式
- 内置无 AI 的 brief 生成器与碰撞/规则检查

## 适用场景

- 建筑师从一个模型生成平面、剖面、图纸与 3D 视图
- 工程师做结构、机电建模与模型检查后复核
- 造价人员导出工程量与 XLSX 估算表
- 通过 MCP 让 agent 在无窗口模式下批量建模并导出 IFC

## 场景标签

 · 领域:建筑工程/CAD-BIM

## 证据(README 行号)

> L5:  A free, open-source CAD-BIM editor that you and your AI use with the same tools.
> L87: Draw by hand, or describe what you need. An AI change arrives as a preview, and your model stays as
> L160: **Developers and agent authors.** A command line, Lua, Python and MCP on the same tools.

## 星数曲线

```mermaid
xychart-beta
    title "datadrivenconstruction/OpenConstructionDesign 星数(近 27 点)"
    x-axis ["2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25"]
    y-axis "stars" 39 --> 324
    line [62, 70, 72, 71, 73, 74, 85, 116, 125, 130, 138, 168, 201, 218, 223, 228, 233, 245, 249, 256, 259, 265, 270, 279, 286, 294, 301]
```

2026-11-26 62 → 2026-12-25 301（+239）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-24 · 置信度 high · 依据 README sha `cbced5391f2f` · [字段定义](../../DATASET.md)*
