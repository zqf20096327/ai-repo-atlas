# southleft/figma-console-mcp

⭐ 3,649 · TypeScript · MIT · 推送 2026-12-22 · [GitHub](https://github.com/southleft/figma-console-mcp) · [官网](https://southleft.com) · 组织维护

**把 Figma 设计系统暴露为 MCP API 供 AI 读写与调试**

面向 Figma 的 MCP 服务器，将设计系统作为 API 提供给 AI 助手（Claude Code、Cursor、Windsurf、Codex、Gemini CLI 等）双向使用：读取变量/组件/样式等结构化数据，在 Figma 中创建组件、帧与布局，管理 token，并运行设计-代码一致性、可访问性（14 项 WCAG 检查）与设计系统健康度的确定性检查。提供 158 个工具，按 toolset 分组加载以控制 token 占用；连接方式有 NPX/本地 Git、Cloud Mode、Remote SSE 三类，能力范围各不相同。需要 Figma Desktop 与个人访问令牌。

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

- 158 个 MCP 工具覆盖设计读取、创建、token 管理与调试
- 双向 token 同步：导出 DTCG 等 10 种格式，代码侧改动可回写 Figma
- 确定性检查：设计-代码 parity、14 项 WCAG 可访问性检查、健康度评分
- toolset 分组加载，工具定义占用从约 60k 降至约 9k tokens

## 适用场景

- 让 AI 助手直接读取我的 Figma 设计系统并按团队规范生成代码
- 从 Figma 变量导出 token 到 CSS/Tailwind/Style Dictionary 等格式
- 在设计交付前对生成的帧与代码做可访问性与 parity 检查
- 把线上网页或 HTML 捕获为可编辑的 Figma 图层

## 场景标签

 · 领域:设计工具/开发工具链

## 证据(README 行号)

> L9: > **Your design system as an API.** A design-system-focused Model Context Protocol server for Figma. It works in bot
> L38: - **🔄 Four ways to connect** - Remote SSE, Cloud Mode, NPX, or Local Git
> L79: - [ ] **Node.js 18+** — Check with `node --version` (Download)

## 星数曲线

```mermaid
xychart-beta
    title "southleft/figma-console-mcp 星数(近 27 点)"
    x-axis ["2026-11-24", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23"]
    y-axis "stars" 3361 --> 3675
    line [3387, 3398, 3428, 3449, 3454, 3460, 3471, 3492, 3515, 3535, 3544, 3546, 3551, 3556, 3569, 3577, 3581, 3585, 3591, 3599, 3609, 3623, 3633, 3634, 3640, 3646, 3649]
```

2026-11-24 3,387 → 2026-12-23 3,649（+262）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-12 · 置信度 high · 依据 README sha `cdbadda38a75` · [字段定义](../../DATASET.md)*
