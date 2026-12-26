# willcoliveira/qualiow-playwright-skills

⭐ 20 · TypeScript · MIT · 推送 2026-12-23 · [GitHub](https://github.com/willcoliveira/qualiow-playwright-skills) · [官网](https://www.npmjs.com/package/wico-playwright-agent-skills) · 个人维护

**为 AI 编码助手生成可复用的 Playwright E2E 测试技能**

一个 CLI 脚手架工具（wico），向 Playwright 项目中写入 `playwright-e2e` 技能文件，供 Claude Code、Cursor、GitHub Copilot 及读取 `.agents/skills/` 的 agent 使用。技能内容是一套 Playwright 测试知识：操作流程（八阶段、置信度门）、MUST/SHOULD/WON'T 约定、定位器与断言、fixtures 与认证、测试数据策略、CI 与 flake 排查等，分 core/templates/workflows/playwright-cli 四个包。CLI 检测项目 Playwright 版本生成对应内容，支持非交互模式、退出码与重运行安全跳过。需 Node.js >= 20.12，在已有 Playwright 项目内运行。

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

- 一条命令为多平台生成技能文件，多平台共享同一份流程定义
- core 包含 11 篇参考文档：流程、约定、定位器、fixtures、CI 与 flake 排查
- workflows 包提供 6 个流程命令及 Claude Code 上的 4 个子代理
- 检测 Playwright 版本并在参考文档中标注版本差异

## 适用场景

- 让编码助手按统一规范编写和审查 Playwright 测试
- CI 中以非交互模式为项目生成测试技能文件
- 为团队沉淀项目专属的测试约定与调试流程

## 场景标签

`提示工程` · 领域:Agent 开发

## 证据(README 行号)

> L3: Reusable Playwright E2E testing knowledge for AI coding assistants, installed as a standard Agent Skill. One command
> L7: Instead of every QA engineer teaching their assistant the same Playwright practices from scratch, you install a cura
> L27: npx wico-playwright-agent-skills init

## 星数曲线

```mermaid
xychart-beta
    title "willcoliveira/qualiow-playwright-skills 星数(近 4 点)"
    x-axis ["2026-11-27", "2026-12-19", "2026-12-24", "2026-12-26"]
    y-axis "stars" 18 --> 21
    line [20, 19, 20, 20]
```

2026-11-27 20 → 2026-12-26 20（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-21 · 置信度 high · 依据 README sha `26e74ba89713` · [字段定义](../../DATASET.md)*
