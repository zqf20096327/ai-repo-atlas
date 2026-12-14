# EL4CTEO/rust-blender-mcp

⭐ 1,383 · Rust · Apache-2.0 · 推送 2026-12-10 · [GitHub](https://github.com/EL4CTEO/rust-blender-mcp) · 个人维护

**给 Blender 加 MCP 服务：Rust 实现的 21 个工具供 LLM 客户端调用**

用 Rust 编写的 Blender MCP 服务器，提供 21 个类型化工具覆盖建模、材质、UV、烘焙、动画、渲染与导出，batch 可单次往返执行最多 200 个调用；每次修改作为事务处理，带撤销、场景 diff 与失败回滚；Python 执行默认受 guarded 策略限制，可用 --exec off 关闭。经 npm 或 cargo 安装后注册到 Claude 等任意 MCP 客户端，要求 Blender 4.2+，支持 Windows/Linux/macOS 及经 TCP+SSH 隧道连接远程 Blender。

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

- 21 个类型化工具覆盖建模/材质/UV/烘焙/动画/渲染/导出，batch 单次最多 200 个调用
- 事务式修改：单步撤销、场景 diff、失败回滚
- 后台渲染支持进度与取消，输出经校验
- --read-only 与 guarded/exec off 等 Python 执行安全策略

## 适用场景

- 通过 Claude 等 MCP 客户端用自然语言操作 Blender 建模
- 批量驱动 Blender 渲染多相机或保存视点
- LLM 代理辅助游戏资产与产品渲染工作流

## 场景标签

 · 领域:3D/创作工具集成

## 证据(README 行号)

> L11: - **21 typed tools** for modelling, materials, UVs, baking, animation, rendering and export, so the model rarely ha
> L31: claude mcp add --scope user blender -- rust-blender-mcp

## 星数曲线

```mermaid
xychart-beta
    title "EL4CTEO/rust-blender-mcp 星数(近 8 点)"
    x-axis ["2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14"]
    y-axis "stars" 0 --> 1512
    line [84, 112, 168, 783, 1160, 1231, 1342, 1383]
```

2026-12-05 84 → 2026-12-14 1,383（+1,299）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-09 · 置信度 high · 依据 README sha `735b69cadfe3` · [字段定义](../../DATASET.md)*
