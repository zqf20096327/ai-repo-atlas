# southleft/figma-console-mcp

⭐ 3,471 · TypeScript · MIT · 推送 2026-11-29 · [GitHub](https://github.com/southleft/figma-console-mcp) · [官网](https://southleft.com) · 个人维护

**面向设计系统的 Figma MCP 服务器：让 AI 提取、创建和调试 Figma 设计**

一个以设计系统为核心的 Model Context Protocol 服务器，将 AI 助手连接到 Figma，支持双向操作（Figma ⇄ 代码）并写入 Figma。提供设计系统提取（变量、组件、样式）、确定性设计-代码一致性检查、可访问性扫描（14 项 WCAG 检查）、双向 token 同步（DTCG JSON 等 10 种格式）、代码库→设计系统提取、FigJam/Slides 操作等 158 个工具（云模式 127 个）。通过工具集分载机制将每条消息的工具定义开销从约 60k token 降至约 9k。需 Node.js 18+ 与 Figma Desktop（NPX/本地模式），提供 Remote SSE、Cloud Mode、NPX、本地 Git 四种接入方式。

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

- 158 个 MCP 工具覆盖设计提取、创建、token 管理、可访问性扫描
- 双向 token 同步：Figma 变量导出为 DTCG JSON 等 10 种格式并回写 Figma
- 工具集按需加载，工具定义开销约 60k 降至约 9k token/消息
- 四种接入方式：Remote SSE、Cloud Mode、NPX、Local Git

## 适用场景

- 让 AI 助手直接读写 Figma 设计与设计 token
- 对生成的代码与 Figma 组件做一致性检查
- 从生产代码库提取设计系统并同步到 Figma
- 对 Figma 文件做 WCAG 可访问性与设计系统健康审计

## 场景标签

 · 领域:设计工具/AI 开发工具链

## 证据(README 行号)

> L9: > **Your design system as an API.** A design-system-focused Model Context Protocol server for Figma. It works in bot
> L38: - **🔄 Four ways to connect** - Remote SSE, Cloud Mode, NPX, or Local Git
> L95: claude mcp add figma-console -s user -e FIGMA_ACCESS_TOKEN=figd_YOUR_TOKEN_HERE -e ENABLE_MCP_APPS=true -- npx -y f

## 星数曲线

```mermaid
xychart-beta
    title "southleft/figma-console-mcp 星数(近 27 点)"
    x-axis ["2026-10-29", "2026-10-30", "2026-10-31", "2026-11-01", "2026-11-02", "2026-11-06", "2026-11-08", "2026-11-10", "2026-11-11", "2026-11-12", "2026-11-13", "2026-11-14", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-01"]
    y-axis "stars" 2507 --> 3558
    line [2619, 2624, 2632, 2633, 2637, 2594, 3208, 3268, 3285, 3293, 3303, 3317, 3318, 3328, 3344, 3359, 3368, 3375, 3384, 3387, 3398, 3428, 3449, 3454, 3460, 3471, 3471]
```

2026-10-29 2,619 → 2026-12-01 3,471（+852）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-30 · 置信度 high · 依据 README sha `a57003ddf362` · [字段定义](../../DATASET.md)*
