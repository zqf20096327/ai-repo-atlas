# sosadly/blockbench-mcp

⭐ 160 · JavaScript · MIT · 推送 2026-12-09 · [GitHub](https://github.com/sosadly/blockbench-mcp) · 个人维护

**让 AI 助手直接控制 Blockbench 编辑器的 MCP 服务器与插件**

由两部分组成：运行在 Blockbench 桌面版内的桥接插件（在 127.0.0.1:8787 提供本地 HTTP 端点）和一个由 AI 客户端启动的 Node MCP 服务器（stdio 传输），将 Blockbench 暴露为 86 个 MCP 工具。AI 可创建 Minecraft Java/Bedrock/GeckoLib 模型、逐像素绘制纹理、搭建骨架、写关键帧动画、安装插件并截图自查；各阶段设有质量门（cube 预算、密度审计、z-fighting 自动修复）。要求 Blockbench 桌面版 4.8+ 与 Node.js 18+，Web 版不支持。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 86 个 MCP 工具覆盖建模、纹理、绑骨、动画与导出全流程
- 阶段间质量门：cube 预算、audit_complexity 密度分级、z-fighting 世界空间检测与自动修复
- generate_animation 生成 idle/walk/run/attack 等基础循环动画，analyze_animation 量化校验
- request_review 人工审核门与 compare_reference 轮廓 IoU 匹配

## 适用场景

- 让 Claude Code/Cursor 等 AI 客户端在 Blockbench 里生成并打磨 Minecraft 模型
- 为 GeckoLib 等 Mod 格式批量产出带绑骨与动画的实体模型
- 导出 glTF 供 Godot/Unity/Blender 后续使用

## 场景标签

 · 领域:游戏美术/3D 建模工具链

## 证据(README 行号)

> L15: **Blockbench MCP** is an open-source Model Context Protocol server that connects AI assistants such as **Claude Cod
> L17: It has **86 MCP tools** over one local connection. They cover blockout, detailing, texturing, rigging, animation an
> L93: - **Blockbench desktop app 4.8+.** The web app cannot host the bridge; see Limitations.

## 星数曲线

```mermaid
xychart-beta
    title "sosadly/blockbench-mcp 星数(近 24 点)"
    x-axis ["2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-20", "2026-12-22", "2026-12-23", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-30", "2026-12-31", "2027-01-01", "2027-01-02"]
    y-axis "stars" 98 --> 164
    line [103, 108, 109, 110, 111, 115, 119, 122, 123, 124, 128, 131, 137, 140, 143, 144, 145, 146, 147, 149, 156, 158, 159, 159]
```

2026-12-04 103 → 2027-01-02 159（+56）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 high · 依据 README sha `f63d3e1da081` · [字段定义](../../DATASET.md)*
