# seehiong/blender-mcp-bridge

⭐ 169 · Python · MIT · 推送 2026-09-13 · [GitHub](https://github.com/seehiong/blender-mcp-bridge) · [官网](https://seehiong.github.io/blender-mcp-bridge/) · 个人维护

**让 AI agent 通过 MCP 远程操控 Blender 建模的桥接服务器与插件**

由两部分组成：安装在 Blender 内的插件负责实际操作 3D 场景；独立的 Python MCP Bridge Server 作为网关，把 MCP 客户端（Claude Desktop、Claude Code、n8n 等）的命令经本地 TCP 转发给插件，暴露约 98 个工具，覆盖建模、雕刻、材质、建筑/MEP 与 3D 打印前检查。内置设计规则知识库（纯 JSON、无 LLM 调用）与多色 3D 打印纹理管线；支持会话录制/回放、Studio 可视化编辑器及带多 provider 的 AI 助手面板。3D 打印工具需 Blender 4.2+。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 98 个 MCP 工具覆盖建模、材质、渲染、建筑/MEP 与 3D 打印检查
- 设计规则知识库纯 JSON 查询，无 LLM/网络调用，毫秒级返回
- 会话录制与回放，支持参数化与分支
- 参考图引导的多色 3D 打印纹理管线，可直接导出 3MF 多材质文件

## 适用场景

- 让 Claude 或 n8n 中的 agent 直接在 Blender 里建模并检查可打印性
- 录制 AI 的工具调用序列形成宏，之后一键回放复现场景
- 为多色 3D 打印自动从参考图生成着色与 3MF 导出

## 场景标签

 · 领域:3D 建模/自动化工具

## 证据(README 行号)

> L22: 2. **MCP Bridge Server**: a standalone Python server (`blender_mcp_bridge/`) that acts
> L28:     Client[Claude / n8n / any MCP client] -- "MCP (HTTP Streamable)" --> Bridge[MCP Bridge Server]

## 星数曲线

```mermaid
xychart-beta
    title "seehiong/blender-mcp-bridge 星数(近 24 点)"
    x-axis ["2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-18", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26"]
    y-axis "stars" 83 --> 176
    line [90, 107, 122, 139, 143, 146, 150, 151, 152, 153, 155, 156, 157, 159, 160, 159, 161, 163, 164, 165, 166, 167, 169, 169]
```

2026-11-27 90 → 2026-12-26 169（+79）


---
*卡片 v1 · prompt 1.4 · 生成 2026-10-24 · 置信度 mid · 依据 README sha `3fcbeb0e8f76` · [字段定义](../../DATASET.md)*
