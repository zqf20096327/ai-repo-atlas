# southleft/figma-console-mcp

⭐ 3,460 · TypeScript · MIT · 推送 2026-11-28 · [GitHub](https://github.com/southleft/figma-console-mcp) · [官网](https://southleft.com) · 个人维护

**把设计系统作为 API 的 Figma MCP 服务器，供 AI 客户端接入**

面向 Figma 的 Model Context Protocol 服务器，连接 Claude 等 AI 客户端，支持双向操作：读取设计变量、组件与样式，写入组件/画框/设计令牌，并运行设计-代码一致性、可访问性（WCAG）与设计系统健康度的确定性检查。提供 158 个工具按工具集加载以降低 token 占用；连接方式包括 Remote SSE（只读）、Cloud Mode（124 工具）、NPX 与本地 Git（全量）。需要 Node.js 18+、Figma Desktop 及 Figma 个人访问令牌。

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

- 158 个工具覆盖读取、写入、令牌管理与实时监控
- 双向令牌同步：导出 DTCG JSON 等 10 种格式并可回推 Figma
- 14 项 WCAG 可访问性检查与设计-代码一致性确定性对比
- 四种接入方式：Remote SSE、Cloud Mode、NPX、本地 Git

## 适用场景

- 让 AI 助手直接读取并生成符合团队设计系统的 Figma 设计
- 用 AI 将生产代码库的实际样式提取为 DTCG 设计令牌
- 在 CI 中审计生成代码与设计系统的一致性与可访问性

## 场景标签

`代码生成` · 领域:编码与开发

## 证据(README 行号)

> L9: > **Your design system as an API.** A design-system-focused Model Context Protocol server for Figma. It works in bot
> L15: Figma Console MCP connects AI assistants (like Claude) to Figma, enabling:
> L38: - **🔄 Four ways to connect** - Remote SSE, Cloud Mode, NPX, or Local Git

## 星数曲线

```mermaid
xychart-beta
    title "southleft/figma-console-mcp 星数(近 27 点)"
    x-axis ["2026-10-27", "2026-10-28", "2026-10-29", "2026-10-30", "2026-10-31", "2026-11-01", "2026-11-02", "2026-11-06", "2026-11-08", "2026-11-10", "2026-11-11", "2026-11-12", "2026-11-13", "2026-11-14", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29"]
    y-axis "stars" 2508 --> 3546
    line [2605, 2611, 2619, 2624, 2632, 2633, 2637, 2594, 3208, 3268, 3285, 3293, 3303, 3317, 3318, 3328, 3344, 3359, 3368, 3375, 3384, 3387, 3398, 3428, 3449, 3454, 3460]
```

2026-10-27 2,605 → 2026-11-29 3,460（+855）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-29 · 置信度 high · 依据 README sha `3f8f56b759d8` · [字段定义](../../DATASET.md)*
