# jangtrinh/design-os-3d-blender

⭐ 153 · Python · NOASSERTION · 推送 2026-12-11 · [GitHub](https://github.com/jangtrinh/design-os-3d-blender) · [官网](https://jangtrinh.github.io/design-os-3d-blender/) · 个人维护

**让编码 agent 在 Blender 5.2 中建模、渲染并校验机械零件的 MCP 服务器与技能**

以 MCP 服务器和 agent 技能两种形态接入 Claude Code、Codex、Gemini CLI 等 agent 工具，暴露四个工具：运行时状态检查、bpy 5.2 知识库检索、spec.json 参数校验、无头 Blender 执行。每次执行以 AGENT_OK/AGENT_FAIL 单行裁决结束，3D 打印生产门控检查几何流形、壁厚与毫米锁定边界。导出 STL 与 glTF，规格以毫米为单位。所有处理在本机完成，README 声明不向外发送数据。需要用户自备 Blender 5.2 二进制。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 四个 MCP 工具：状态检查、知识库检索、规格校验、无头执行
- AGENT_OK/AGENT_FAIL 机器可读执行契约
- 3D 打印生产门控：流形、壁厚、毫米边界检查
- 提供键盘 CK-001 与桌面机器人 DC-01 等完整构建案例

## 适用场景

- 用自然语言描述零件并生成可打印的 STL/glTF
- 在打印前校验壁厚、公差与几何有效性
- 为 Claude Code/Codex 安装 Blender bpy 技能

## 场景标签

 · 领域:3D 设计/CAD 自动化

## 证据(README 行号)

> L5: **An MCP server and agent skill for Blender 5.2.** Your coding agent models, renders and checks mechanical parts on 
> L107: The MCP server exposes **four tools**. That is the count in `src/design_os_3d_blender_mcp/server.py` on this branc

## 星数曲线

```mermaid
xychart-beta
    title "jangtrinh/design-os-3d-blender 星数(近 19 点)"
    x-axis ["2026-11-27", "2026-11-28", "2026-11-30", "2026-12-03", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-23", "2026-12-26"]
    y-axis "stars" 118 --> 156
    line [121, 122, 123, 124, 128, 130, 133, 141, 143, 144, 145, 146, 147, 149, 150, 151, 152, 153, 153]
```

2026-11-27 121 → 2026-12-26 153（+32）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 high · 依据 README sha `0ee22618ac46` · [字段定义](../../DATASET.md)*
