# PyModel/designer-skill

⭐ 56 · JavaScript · MIT · 推送 2026-11-29 · [GitHub](https://github.com/PyModel/designer-skill) · [官网](https://niblet.pymodel.com/) · 组织维护

**给编码 Agent 提供 UI 设计能力的即插即用 MCP 服务**

以 MCP 服务器与 Agent skill 形式分发的前端设计工具集：提供 25 个设计参考文档与 26 个 UX 参考、意图路由（如把 "make it pop" 映射到设计动词）、WCAG 2.2 对比度检查、设计令牌转换（DTCG→CSS/Tailwind）、44 条规则的静态审查门（review_and_gate）以及基于项目自身 Playwright/axe-core 的渲染页面检查。核心功能无 key 可用；可选的 Niblet 目录（真实界面参考、授权字体图标、React 组件源码）需 NIBLET_TOKEN。支持 Claude Code、Codex、Cursor、VS Code 等多种客户端接入，需 Node 22+。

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

- 一条粘贴命令或各客户端插件市场安装，支持 Claude Code/Codex/Cursor/VS Code 等 MCP 客户端
- 44 条规则的确定性静态审查门，状态只有 FAIL 或 NOT_VERIFIED
- verify_rendered 复用项目自身 Playwright 与 axe-core 检查渲染页面
- 核心无 key 无账户可用，Niblet 目录为可选增强

## 适用场景

- 让编码 Agent 按设计规范重做定价页而不破坏功能
- 在设计与实现流程中给 Agent 加载按需的设计参考资料
- 对生成的 UI 做对比度、反模式与渲染可访问性检查

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L3: **Plug-and-play MCP. UI superpowers for your agent.**
> L41: |🔵 **MCP only, any client**|`claude mcp add -s user designer-skill -- npx -y @pymodel/designer-skill-mcp` (same arg
> L50: `@latest` tracks npm; teams pin `@pymodel/designer-skill-mcp@0.27.0`. Plugin skill content updates separately (`/pl

## 星数曲线

```mermaid
xychart-beta
    title "PyModel/designer-skill 星数(近 8 点)"
    x-axis ["2026-10-28", "2026-10-29", "2026-11-06", "2026-11-08", "2026-11-19", "2026-11-22", "2026-11-23", "2026-11-30"]
    y-axis "stars" 47 --> 57
    line [49, 50, 48, 52, 53, 54, 56, 56]
```

2026-10-28 49 → 2026-11-30 56（+7）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-30 · 置信度 high · 依据 README sha `51a7cdb32672` · [字段定义](../../DATASET.md)*
