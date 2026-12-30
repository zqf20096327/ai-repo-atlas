# datadrivenconstruction/OpenConstructionDesign

⭐ 318 · Rust · AGPL-3.0 · 推送 2026-12-29 · [GitHub](https://github.com/datadrivenconstruction/OpenConstructionDesign) · [官网](https://openconstructiondesign.com) · 组织维护

**开源 CAD-BIM 编辑器：人与 AI 用同一套工具建模**

免费的桌面/浏览器/CLI 三形态 CAD-BIM 编辑器，许可 AGPL-3.0，支持 IFC 读写与 ERP 连接。AI 集成有三种路径：编辑器内置助手（Ctrl+J，产出可 Apply/Reject 的模型草稿）、任意支持 MCP over HTTP 的客户端（编辑器内开 MCP 服务器或无窗口 `ddc tool serve`）、以及无 MCP 时 agent 直接写 Lua 脚本经 `ddc run`/`ddc check` 循环构建。v2.1.1 提供含 221 个工具的目录，亦可单命令调用或经 Python 包调用。提供 Windows/macOS/Linux 安装包与浏览器版本。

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

- 内置助手、MCP 接入、纯 CLI/Lua 脚本三条 AI 协作路径，共享同一工具目录（v2.1.1 为 221 个工具）
- 支持 IFC 读写与 xlsx 导出、ERP 连接
- AI 改动以草稿形式呈现，Apply 前模型不变，且可整步撤销
- 可接入自有 AI 提供商或本地模型

## 适用场景

- 用自然语言让 AI 在建筑模型中布置家具、标记门窗与防火等级
- 让命令行 agent 通过 MCP 或 Lua 脚本批量生成与修订 BIM 构件
- 导入导出 IFC 与现有 CAD-BIM 流程交换数据

## 场景标签

`AI 助手` `代码生成` · 领域:编码与开发

## 证据(README 行号)

> L5:  A free, open-source CAD-BIM editor that you and your AI use with the same tools.
> L94: Nothing to connect. An agent that can write a file and run a command writes a Lua script, builds
> L157: builds a model from a brief without AI, `ddc --help` lists the rest. The

## 星数曲线

```mermaid
xychart-beta
    title "datadrivenconstruction/OpenConstructionDesign 星数(近 27 点)"
    x-axis ["2026-12-01", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-30"]
    y-axis "stars" 49 --> 342
    line [73, 74, 85, 116, 125, 130, 138, 168, 201, 218, 223, 228, 233, 245, 249, 256, 259, 265, 270, 279, 286, 294, 301, 305, 310, 311, 318]
```

2026-12-01 73 → 2026-12-30 318（+245）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-28 · 置信度 high · 依据 README sha `6d06f35efd99` · [字段定义](../../DATASET.md)*
