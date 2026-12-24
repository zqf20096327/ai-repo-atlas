# datadrivenconstruction/OpenConstructionDesign

⭐ 294 · Rust · AGPL-3.0 · 推送 2026-12-23 · [GitHub](https://github.com/datadrivenconstruction/OpenConstructionDesign) · [官网](https://openconstructiondesign.com) · 组织维护

**AI 与人共用 144 个工具共同建模的开源 CAD-BIM 编辑器**

以 Rust 编写、自带几何内核与文件读取器的 CAD-BIM 编辑器，提供桌面、浏览器（WebAssembly）与 CLI 三种形态。内置助手、MCP agent 与 `ddc` 命令行共用同一 144 工具目录，AI 修改以预览呈现、按 Apply 后才落盘，每步修改可撤销并记录作者；支持手动建模，可不使用 AI。项目为单个 SQLite 文件并保存完整变更历史，可导入导出 IFC2X3/4/4.3、DWG/DXF 等，并通过 `ddc publish` 与 OpenConstructionERP 双向连接生成估价。README 声明其为早期软件（v1.x），格式与接口可能变动，且未做代码签名。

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

- AI 助手、MCP agent 与 CLI 共用同一 144 工具目录，修改需 Apply 确认
- IFC2X3/IFC4/IFC4.3 双向读写，DWG/DXF 导入，XLSX 估价簿导出
- MCP 服务器仅监听 127.0.0.1:47621，带令牌签发与撤销
- 项目为单个 SQLite 文件，含完整变更历史与版本比较

## 适用场景

- 用自然语言描述建筑需求生成模型草稿，检查预览后应用
- 通过 MCP 让外部 agent 操作同一 CAD-BIM 模型
- 将模型发布到 OpenConstructionERP 生成估价与采购
- 在离线无账号环境下进行 CAD-BIM 设计

## 场景标签

`AI 助手` · 领域:对话与助手

## 证据(README 行号)

> L26: readers. Ask the built-in assistant, connect an agent over MCP or script it from the command line:
> L61:  bedrooms"*, using your own provider or a local model, or draw walls, floors and roofs by hand
> L72: |**AI design and edit**|Describe a building or a change in plain words. The assistant, an MCP agent and `ddc tool` 

## 星数曲线

```mermaid
xychart-beta
    title "datadrivenconstruction/OpenConstructionDesign 星数(近 27 点)"
    x-axis ["2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24"]
    y-axis "stars" 0 --> 322
    line [6, 62, 70, 72, 71, 73, 74, 85, 116, 125, 130, 138, 168, 201, 218, 223, 228, 233, 245, 249, 256, 259, 265, 270, 279, 286, 294]
```

2026-11-25 6 → 2026-12-24 294（+288）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 high · 依据 README sha `9cd824493b5c` · [字段定义](../../DATASET.md)*
