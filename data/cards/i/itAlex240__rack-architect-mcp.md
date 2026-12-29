# itAlex240/rack-architect-mcp

⭐ 37 · TypeScript · MIT · 推送 2026-12-21 · [GitHub](https://github.com/itAlex240/rack-architect-mcp) · [官网](https://mcp.rackarchitect.dev/) · 个人维护 · 中文 README

**供 AI agent 规划 10/19 英寸机架并生成 3D 打印件的 MCP 服务器**

以 MCP 服务器形式提供的机架规划工具：通过 rack.yaml 单一状态文件管理设备、线缆、VLAN 与 IP，由确定性引擎按毫米级计算坐标、AABB 碰撞与插头间隙，提供 5 阶段校验（26 类诊断码）并返回结构化修复建议供 agent 自纠错；可生成 2D SVG CAD 图纸与参数化 .SCAD/.STL 3D 打印文件。提供托管远程 MCP 端点（零安装）、本地 Node.js/pnpm、Docker 自托管与 CLI 无头导出四种运行方式，并附 MIT 许可的 Agent Skill。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 5 阶段校验引擎，26 类确定性诊断码与结构化修复建议
- 100 个硬件蓝图目录、一键布局优化与拖拽碰撞预览
- 参数化 OpenSCAD 生成与可直接切片的 ASCII .STL 导出
- 托管远程 MCP（Streamable HTTP/SSE）带会话隔离的实时 3D Digital Twin

## 适用场景

- 让 AI agent 代为规划 10 寸迷你机架并自动修复碰撞与 PoE 超载
- 为 homelab 生成毫米精度的 2D CAD 图纸与 BOM
- 为 sub-U 设备生成可直接 3D 打印的托架 STL 文件

## 场景标签

 · 领域:硬件规划/CAD 工具

## 证据(README 行号)

> L3: **The Open-Source, Agent-First "Rack-as-Code" Planning, 5-Stage Validation, Parametric 3D-Print (`.scad`/`.stl`) & L
> L92: # Validate any rack.yaml and print the ASCII Elevation Plan + Diagnostics

## 星数曲线

```mermaid
xychart-beta
    title "itAlex240/rack-architect-mcp 星数(近 7 点)"
    x-axis ["2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-28", "2026-12-29"]
    y-axis "stars" 10 --> 39
    line [12, 26, 34, 35, 36, 37, 37]
```

2026-12-19 12 → 2026-12-29 37（+25）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 mid · 依据 README sha `2ab899b0a419` · [字段定义](../../DATASET.md)*
