# zinin/sketchup-mcp2

⭐ 128 · Ruby · MIT · 推送 2026-11-26 · [GitHub](https://github.com/zinin/sketchup-mcp2) · 个人维护

**让 Claude 等 MCP 客户端对 SketchUp 进行提示驱动的 3D 建模**

由 Python MCP 服务器与 SketchUp Ruby 扩展组成的桥接工具：服务器经 Model Context Protocol 向 AI 客户端暴露类型化工具，扩展在 SketchUp 内运行 TCP 服务器并将工具调用应用到实时模型。提供几何创建、布尔运算、材质、榫卯、多格式导出、场景查询等工具，带 HMAC token 认证与每调用单步撤销。默认启用 eval_ruby 任意 Ruby 执行，需在设置中手动关闭。MIT 许可，自 mhyrr/sketchup-mcp 分叉后重写。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- MCP 服务器 + SketchUp Ruby 扩展的双端桥接架构，PyPI 分发
- 工具覆盖几何/布尔/材质/榫卯/导出（skp/obj/dae/stl/png/jpg）/场景内省
- HMAC nonce token 认证，token 不经网络传输，支持多客户端同时连接
- eval_ruby 逃生舱口执行任意 Ruby，默认开启并可关闭

## 适用场景

- 用自然语言提示在 SketchUp 中生成和修改 3D 模型
- 将扫描图纸或书籍页面交给 Claude Code 逐步建模
- 导出 STL 供 3D 打印使用

## 场景标签

 · 领域:3D建模/CAD 工具链

## 证据(README 行号)

> L5: > Connect Claude (or any MCP-aware AI client) to SketchUp for prompt-driven 3D modeling.
> L13: - **Python MCP server** (`sketchup-mcp2` on PyPI) gives the AI client typed tools over the Model Context Protocol.
> L14: - **SketchUp extension** (Ruby) runs a TCP server inside SketchUp and applies those tool calls to the live model.

## 星数曲线

```mermaid
xychart-beta
    title "zinin/sketchup-mcp2 星数(近 24 点)"
    x-axis ["2026-12-03", "2026-12-04", "2026-12-05", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-30", "2026-12-31", "2027-01-01"]
    y-axis "stars" 78 --> 132
    line [82, 85, 86, 87, 89, 90, 91, 94, 96, 99, 100, 101, 102, 103, 104, 105, 108, 111, 115, 117, 118, 125, 128, 128]
```

2026-12-03 82 → 2027-01-01 128（+46）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-29 · 置信度 high · 依据 README sha `cc84eaf94b36` · [字段定义](../../DATASET.md)*
