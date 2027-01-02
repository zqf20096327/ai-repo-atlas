# EL4CTEO/rust-blender-mcp

⭐ 1,857 · Rust · Apache-2.0 · 推送 2026-12-23 · [GitHub](https://github.com/EL4CTEO/rust-blender-mcp) · 个人维护

**给 Blender 用户的 Rust 版 MCP 服务器，加速 AI 工具调用**

用 Rust 实现的 Blender MCP 服务器，为 Claude 等 MCP 客户端提供 21 个类型化工具，覆盖建模、材质、UV、烘焙、动画、渲染与导出，模型无需频繁写 Python。每次修改以事务方式执行：单步撤销、场景差异回传、失败回滚；batch 可一次往返运行最多 200 个调用。支持后台渲染与进度取消、多种视觉诊断图像、受控 Python 执行策略（--exec off/guarded/full）、只读模式与远程 TCP 连接。依赖 Blender 4.2+，支持 Windows/Linux/macOS。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 21 个类型化工具覆盖建模/材质/UV/烘焙/动画/渲染/导出，batch 一次往返最多 200 个调用
- 每次修改为事务：单步撤销、场景差异、失败回滚
- guarded Python 执行策略与 --read-only 模式
- 支持远程 Blender 的 TCP 连接与 token 握手

## 适用场景

- 让 Claude 通过 MCP 直接操作 Blender 建模与渲染
- 批量生成游戏资产或产品渲染图
- 通过 SSH 隧道远程控制渲染机上的 Blender

## 场景标签

`图像生成` `GUI 自动化` · 领域:效率与自动化

## 证据(README 行号)

> L13: - **21 typed tools** for modelling, materials, UVs, baking, animation, rendering and export, so the model rarely ha
> L33: claude mcp add --scope user blender -- rust-blender-mcp

## 星数曲线

```mermaid
xychart-beta
    title "EL4CTEO/rust-blender-mcp 星数(近 26 点)"
    x-axis ["2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-30", "2026-12-31", "2027-01-01", "2027-01-02"]
    y-axis "stars" 0 --> 2034
    line [84, 112, 168, 783, 1160, 1231, 1342, 1383, 1420, 1501, 1524, 1575, 1597, 1620, 1652, 1683, 1699, 1722, 1733, 1746, 1770, 1784, 1826, 1846, 1857, 1857]
```

2026-12-05 84 → 2027-01-02 1,857（+1,773）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-16 · 置信度 high · 依据 README sha `5b54838daa69` · [字段定义](../../DATASET.md)*
