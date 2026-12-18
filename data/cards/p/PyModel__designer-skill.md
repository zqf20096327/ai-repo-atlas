# PyModel/designer-skill

⭐ 56 · JavaScript · MIT · 推送 2026-12-15 · [GitHub](https://github.com/PyModel/designer-skill) · [官网](https://niblet.pymodel.com/) · 组织维护

**给编码 agent 接入设计技能与校验工具的即插即用 MCP 服务器**

以 MCP 服务器与 skill 形式发布的设计能力包：通过一行命令安装到 Claude Code、Codex、Cursor、VS Code 等客户端，为 agent 提供 25 个设计参考文档与 26 个 UX 参考、意图路由（将模糊表述映射为设计动词）、44 条规则的静态检测器、WCAG 对比度检查、设计令牌转换以及基于 Playwright/axe-core 的渲染检查。核心路径无需 API key；可选 Niblet 目录服务提供真实屏幕参考与许可素材。要求 Node 22+。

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

- 一行命令安装到 Claude Code/Codex/Cursor/VS Code 等 MCP 客户端，核心功能 keyless
- 25 个设计参考 + 26 个 ux/* 参考，按需加载，安装自包含
- 44 条规则的确定性静态检测器与 review_and_gate 门禁（状态仅为 FAIL/NOT_VERIFIED）
- check_contrast 与 verify_rendered（复用项目自身 Playwright 与 axe-core）

## 适用场景

- 让编码 agent 在写前端时获取排版、配色、动效等设计指引
- 对生成页面执行静态设计规则门禁与可访问性检查
- 在浏览器中验证本地页面：控制台错误、图片损坏、文本裁剪、溢出
- 将 W3C Design Tokens JSON 转换为 CSS 变量或 Tailwind v4 主题块

## 场景标签

`编码 Agent` `浏览器自动化` `代码审查` · 领域:效率与自动化

## 证据(README 行号)

> L3: **Plug-and-play MCP. UI superpowers for your agent.**
> L23: **Paste into your agent** (Claude Code, Codex, Cursor, any MCP client). It installs the skill, wires the MCP and ve
> L50: `@latest` tracks npm; teams pin `@pymodel/designer-skill-mcp@0.27.0`. Plugin skill content updates separately (`/pl

## 星数曲线

```mermaid
xychart-beta
    title "PyModel/designer-skill 星数(近 4 点)"
    x-axis ["2026-11-19", "2026-11-22", "2026-11-23", "2026-12-18"]
    y-axis "stars" 52 --> 57
    line [53, 54, 56, 56]
```

2026-11-19 53 → 2026-12-18 56（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 high · 依据 README sha `9eedc784931a` · [字段定义](../../DATASET.md)*
