# datadrivenconstruction/OpenConstructionDesign

⭐ 138 · Rust · AGPL-3.0 · 推送 2026-12-06 · [GitHub](https://github.com/datadrivenconstruction/OpenConstructionDesign) · [官网](https://openconstructiondesign.com) · 组织维护

**开源 CAD-BIM 编辑器：AI 驱动建筑建模并支持 IFC 往返**

用 Rust 编写的 CAD-BIM 编辑器，自带几何内核，运行于 Windows/Linux/浏览器。用户通过内置 AI 对话、MCP 或 JSON brief 描述建筑，编辑器生成墙体、房间、门窗与机电设施的预览，按 Apply 后才写入模型；模型及变更历史存于本地 SQLite 文件，支持 IFC2X3/4/4.3 导入导出、Lua 脚本建模、DWG/DXF 读取、PDF/SVG 出图与碰撞检查。通过 ERP 链接（ddc gen/publish）与同团队的 OpenConstructionERP 同步工程量与估算。未按 Apply 前模型不变，项目格式与 API 仍可能在版本间变动。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `viral` | AGPL-3.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | `idea` | |

## 能力要点

- AI 预览 + Apply 确认机制，生成结果不改模型
- IFC2X3/4/4.3 全程导入导出，模型存于单一 SQLite 文件
- JSON brief 一键生成整栋建筑，Lua 脚本参数化建模
- MCP 接入，云端模型自带 key 或本地模型均可

## 适用场景

- 用自然语言或 brief 生成住宅、场馆等建筑模型
- 在浏览器里零安装试编辑 IFC 项目
- 把模型工程量发布到 OpenConstructionERP 生成估算
- 用 Lua 脚本批量生成穹顶、塔楼等参数化结构

## 场景标签

 · 领域:建筑工程/CAD-BIM

## 证据(README 行号)

> L5:  A free, open-source CAD-BIM editor that your AI can drive.
> L62: OpenConstructionDesign is a CAD-BIM editor written in Rust, with its own geometry kernel and file
> L63: readers. You describe a building in the built-in chat, over MCP or as a JSON brief; the editor

## 星数曲线

```mermaid
xychart-beta
    title "datadrivenconstruction/OpenConstructionDesign 星数(近 12 点)"
    x-axis ["2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07"]
    y-axis "stars" 0 --> 151
    line [6, 62, 70, 72, 71, 73, 74, 85, 116, 125, 130, 138]
```

2026-11-25 6 → 2026-12-07 138（+132）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-05 · 置信度 high · 依据 README sha `96e92287a640` · [字段定义](../../DATASET.md)*
