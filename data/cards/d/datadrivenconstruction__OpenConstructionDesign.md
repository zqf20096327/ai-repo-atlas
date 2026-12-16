# datadrivenconstruction/OpenConstructionDesign

⭐ 249 · Rust · AGPL-3.0 · 推送 2026-12-16 · [GitHub](https://github.com/datadrivenconstruction/OpenConstructionDesign) · [官网](https://openconstructiondesign.com) · 组织维护

**开源 CAD-BIM 编辑器：AI 与人共用 144 个工具同建模型**

用 Rust 编写的 CAD-BIM 编辑器，自带几何内核与文件读取器，支持 Windows/Linux/macOS 安装包、浏览器（WebAssembly）版本与 `ddc` 命令行工具。内置 AI 助手、MCP 服务器（144 个目录工具+11 个会话工具）与 CLI/Lua 脚本共用同一工具目录，所有变更以预览形式呈现，需手动 Apply 才生效。项目存为单个 SQLite 文件并保留完整变更历史；支持 IFC2X3/IFC4/IFC4.3 进出、DWG/DXF 导入、PDF/SVG 图纸导出，并与 OpenConstructionERP 双向联动生成估价。AGPL-3.0 许可，可离线运行、无需账户。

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

- AI 助手、MCP agent、CLI 共用同一 144 工具目录，变更以预览+Apply 生效
- IFC2X3/4/4.3 双向读写，DWG/DXF 导入，PDF/SVG 图纸与 XLSX 估价导出
- 项目为单 SQLite 文件，含完整可撤销的变更历史与版本对比
- MCP 服务器仅监听 127.0.0.1:47621，带令牌签发与一键吊销

## 适用场景

- 用自然语言描述建筑需求，生成构件模型预览后确认应用
- 让 MCP agent 通过工具目录自动化编辑 CAD-BIM 模型
- 导出 IFC 与图纸，并将模型工程量发布到 ERP 做估价排程
- 无网络环境下本地建模与脚本化批量建模

## 场景标签

 · 领域:建筑工程/CAD-BIM 工具

## 证据(README 行号)

> L5:  Free, open-source CAD-BIM editor. Describe it &mdash; AI builds it.
> L25: OpenConstructionDesign is a CAD-BIM editor written in Rust, with its own geometry kernel and file
> L71: |**AI design and edit**|Describe a building or a change in plain words. The assistant, an MCP agent and `ddc tool` 
> L143: |AI (optional)|Your own provider key (chat completions or messages API) or a local model server; none needed for h

## 星数曲线

```mermaid
xychart-beta
    title "datadrivenconstruction/OpenConstructionDesign 星数(近 19 点)"
    x-axis ["2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16"]
    y-axis "stars" 0 --> 268
    line [6, 62, 70, 72, 71, 73, 74, 85, 116, 125, 130, 138, 168, 201, 218, 223, 228, 233, 245]
```

2026-11-25 6 → 2026-12-16 245（+239）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-13 · 置信度 high · 依据 README sha `d82ef1fc70b9` · [字段定义](../../DATASET.md)*
