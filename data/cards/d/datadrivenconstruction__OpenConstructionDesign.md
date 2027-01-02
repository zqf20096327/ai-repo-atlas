# datadrivenconstruction/OpenConstructionDesign

⭐ 325 · Rust · AGPL-3.0 · 推送 2026-12-31 · [GitHub](https://github.com/datadrivenconstruction/OpenConstructionDesign) · [官网](https://openconstructiondesign.com) · 组织维护

**人机共用 241 个工具的开源 CAD-BIM 建模编辑器**

一个免费开源的 CAD-BIM 编辑器，支持桌面端、浏览器与 CLI 使用，提供 IFC 读写、DXF、ERP 导出（xlsx）。AI 相关机制分三条路径：编辑器内置助手（Ctrl+J，生成可 Apply/Reject 的模型草稿）、任意 MCP 客户端经 HTTP 接入同一 221 工具目录（89 读 + 132 改）、无 MCP 时 agent 写 Lua 脚本经 ddc run/ddc check 迭代构建与修复。许可证为 AGPL-3.0。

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

- 内置 AI 助手与外部 agent 共用同一工具目录（221 个工具）
- MCP over HTTP / stdio 服务器，支持无窗口 CLI 服务模式
- 无 MCP 路径：agent 编写 Lua 脚本，ddc run 构建并 ddc check 校验修复
- 提供 Windows/macOS/Linux 安装包与浏览器版本，IFC/xlsx 导出

## 适用场景

- 通过自然语言在模型中生成家具布置、构件标注等草稿
- 让自有 MCP agent 自动生成门表、防火等级等图纸内容
- 用脚本批量建模并自动校验构件冲突与悬空

## 场景标签

 · 领域:工程/AEC CAD-BIM

## 证据(README 行号)

> L5:  A free, open-source CAD-BIM editor that you and your AI use with the same tools.
> L42:  Three ways to work with an AI agent. In the editor: you type a request, it shows a draft, you press Apply. Your ow
> L107: Nothing to connect. An agent that can write a file and run a command writes a Lua script, builds

## 星数曲线

```mermaid
xychart-beta
    title "datadrivenconstruction/OpenConstructionDesign 星数(近 27 点)"
    x-axis ["2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-30", "2026-12-31", "2027-01-01", "2027-01-02"]
    y-axis "stars" 96 --> 345
    line [116, 125, 130, 138, 168, 201, 218, 223, 228, 233, 245, 249, 256, 259, 265, 270, 279, 286, 294, 301, 305, 310, 311, 318, 322, 325, 325]
```

2026-12-04 116 → 2027-01-02 325（+209）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-31 · 置信度 high · 依据 README sha `dfcbe104f92a` · [字段定义](../../DATASET.md)*
