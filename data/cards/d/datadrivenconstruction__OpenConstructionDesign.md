# datadrivenconstruction/OpenConstructionDesign

⭐ 311 · Rust · AGPL-3.0 · 推送 2026-12-27 · [GitHub](https://github.com/datadrivenconstruction/OpenConstructionDesign) · [官网](https://openconstructiondesign.com) · 个人维护

**人机共用同一套工具的开源 CAD-BIM 编辑器，桌面/浏览器/CLI/MCP**

免费开源的 CAD-BIM 编辑器，用户与 AI 代理使用同一套工具目录操作同一模型（版本 2.1.1 为 221 个工具）。提供三种 AI 工作方式：编辑器内置助手（Ctrl+J 生成可 Apply/Reject 的草稿）、任意 MCP over HTTP 客户端接入（含无窗口的 ddc tool serve）、以及纯文件+命令行的 Lua 脚本路径（ddc run/ddc check）。支持 IFC/xlsx 导出、ERP 连接，提供 Windows/macOS/Linux 安装包与浏览器版，AGPL-3.0 许可。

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

- 内置 AI 助手以模型草稿形式回应请求，支持 Apply/Reject 与单步撤销
- MCP over HTTP 服务器模式，任意 MCP 客户端可接入同一工具目录
- 无 MCP 的纯命令行路径：AI 写 Lua 脚本，ddc run 构建并 ddc check 校验
- IFC4 与 xlsx 导出，README 展示多个 AI 代理生成的建筑/机械模型

## 适用场景

- 在编辑器里用自然语言布置房间家具并手动微调
- 让外部 MCP 代理批量编号房间、标记门窗并生成门窗表图纸
- 用 Lua 脚本参数化生成钢构件与节点并跑碰撞检查
- 从 IFC 导入导出并与 ERP 系统对接

## 场景标签

 · 领域:建筑工程/CAD-BIM

## 证据(README 行号)

> L5:  A free, open-source CAD-BIM editor that you and your AI use with the same tools.
> L45: Bring your own AI provider or a local model: AI assistant.

## 星数曲线

```mermaid
xychart-beta
    title "datadrivenconstruction/OpenConstructionDesign 星数(近 27 点)"
    x-axis ["2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27"]
    y-axis "stars" 48 --> 333
    line [72, 71, 73, 74, 85, 116, 125, 130, 138, 168, 201, 218, 223, 228, 233, 245, 249, 256, 259, 265, 270, 279, 286, 294, 301, 305, 310]
```

2026-11-28 72 → 2026-12-27 310（+238）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 mid · 依据 README sha `8830f6a673ef` · [字段定义](../../DATASET.md)*
