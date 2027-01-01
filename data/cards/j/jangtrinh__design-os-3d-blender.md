# jangtrinh/design-os-3d-blender

⭐ 157 · Python · NOASSERTION · 推送 2026-12-26 · [GitHub](https://github.com/jangtrinh/design-os-3d-blender) · [官网](https://jangtrinh.github.io/design-os-3d-blender/) · 个人维护 · 中文 README

**让编码 agent 通过 MCP 驱动 Blender 建模、渲染与 3D 打印校验的工具**

面向 Blender 5.2 的 MCP 服务器与 agent 技能：提供四个工具（运行时状态、bpy 知识库检索、spec 校验、无头执行），以 AGENT_OK/AGENT_FAIL 单行作为机器可读判定，附带 3D 打印生产门（检查流形、壁厚、毫米锁定边界）。通过 Claude Code 插件或 git clone+pip 安装到 Codex/Gemini CLI/Cursor 等客户端，需设置 BLENDER_BIN 指向本机 Blender 5.2 可执行文件。许可为 PolyForm Shield 1.0.0，禁止转售或衍生竞品。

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

- 四个 MCP 工具：运行时状态、bpy 知识库检索、spec 校验、无头执行
- AGENT_OK/AGENT_FAIL 机器可读执行契约与 3D 打印生产门
- 支持 Claude Code/Codex/Gemini CLI/Cursor/Windsurf 等多 agent 客户端
- 数据不出本机，仓库含键盘与桌面机器人完整示例构建

## 适用场景

- 用自然语言让 coding agent 生成并校验机械零件模型
- 3D 打印前对零件做壁厚与流形几何检查
- 检索经过验证的 bpy 5.2 知识库后再写脚本

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L5: **An MCP server and agent skill for Blender 5.2.** Your coding agent models, renders and checks mechanical parts on 
> L119: The MCP server exposes **four tools**. That is the count in `src/design_os_3d_blender_mcp/server.py` on this branc
> L132: The Claude Code, Codex and other agent plugins install the same skill, `skills/design-os-3d-blender/SKILL.md`. `/d

## 星数曲线

```mermaid
xychart-beta
    title "jangtrinh/design-os-3d-blender 星数(近 18 点)"
    x-axis ["2026-12-02", "2026-12-03", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-23", "2026-12-31", "2027-01-01"]
    y-axis "stars" 120 --> 160
    line [123, 124, 128, 130, 133, 141, 143, 144, 145, 146, 147, 149, 150, 151, 152, 153, 157, 157]
```

2026-12-02 123 → 2027-01-01 157（+34）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 high · 依据 README sha `99ca0f998750` · [字段定义](../../DATASET.md)*
