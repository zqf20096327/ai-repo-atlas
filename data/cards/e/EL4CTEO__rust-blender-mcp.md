# EL4CTEO/rust-blender-mcp

⭐ 1,501 · Rust · Apache-2.0 · 推送 2026-12-14 · [GitHub](https://github.com/EL4CTEO/rust-blender-mcp) · 个人维护

**给 Blender 用户的 Rust 实现 MCP 服务器，加速 AI 工具调用**

用 Rust 编写的 Blender MCP 服务器：提供 21 个类型化工具覆盖建模、材质、UV、烘焙、动画、渲染与导出，batch 可一次往返执行最多 200 个调用；每次修改以事务方式执行（单一撤销步骤、场景 diff、失败回滚）。需 Blender 4.2+，支持 Windows/Linux/macOS，可配 --read-only 与 --exec guarded/off 等安全选项，支持远程 TCP 连接与 SSH 隧道。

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

- 21 个类型化工具 + batch 单次最多 200 个调用
- 事务式修改：单步撤销、场景 diff、失败回滚
- 后台渲染带进度、取消与输出校验
- --read-only 与 guarded Python 执行策略

## 适用场景

- 让 Claude 等 MCP 客户端操作 Blender 建模与渲染
- 批量生成游戏资产并导出
- 通过 SSH 隧道连接远程渲染机上的 Blender

## 场景标签

 · 领域:3D/创作工具链

## 证据(README 行号)

> L11: - **21 typed tools** for modelling, materials, UVs, baking, animation, rendering and export, so the model rarely ha
> L16: - Windows, Linux and macOS. Blender 4.2 or newer.

## 星数曲线

```mermaid
xychart-beta
    title "EL4CTEO/rust-blender-mcp 星数(近 10 点)"
    x-axis ["2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16"]
    y-axis "stars" 0 --> 1642
    line [84, 112, 168, 783, 1160, 1231, 1342, 1383, 1420, 1501]
```

2026-12-05 84 → 2026-12-16 1,501（+1,417）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-15 · 置信度 high · 依据 README sha `3b71ee6a6aa3` · [字段定义](../../DATASET.md)*
