# Hilbert-beinghappy/seektty

⭐ 182 · TypeScript · MIT · 推送 2026-12-28 · [GitHub](https://github.com/Hilbert-beinghappy/seektty) · 个人维护 · 中文 README

**给 DeepSeek Harness 的 Claude Code 风格终端工作区界面**

SeekTTY 是面向 DeepSeek Harness（dsh）的终端界面插件：在一个终端工作区内调用 Harness 原生的 Agent、Session、模型、权限、Profile、插件与持久化服务，自身不持有运行时状态。模型、Provider、Skill、MCP 服务器等能力目录从运行中的 Harness 动态发现，上游 Bundle 新增能力无需改动 SeekTTY。可选 Clarify 插件提供 /clarify 引导式需求澄清流程，产出可审阅 Draft 后交由 Harness 原生 /plan 生成实施计划。MIT 许可，跨 Windows/macOS/Linux。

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

- 从运行中的 Harness 动态发现模型、Provider、Skill、MCP 等能力，不硬编码
- /clarify 引导式需求澄清，产出 Draft 后衔接 Harness 原生 /plan
- 支持流式 Markdown、语法高亮、Agent Tree 子代理浏览、队列/权限交互
- VS Code 主题导入、自定义配色、中英文界面实时切换

## 适用场景

- 在终端里管理 DeepSeek Harness 的会话、模型与权限配置
- 用 /clarify 澄清模糊需求后生成实施计划
- 在多个子代理间巡视待审批事项并切换会话

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L7:  A terminal workspace for DeepSeek Harness.
> L29: Run `deepseek` from a project directory to use the native Agent, Session, model, permission, Settings, Profile, plu

## 星数曲线

```mermaid
xychart-beta
    title "Hilbert-beinghappy/seektty 星数(近 5 点)"
    x-axis ["2026-12-01", "2026-12-16", "2026-12-25", "2026-12-28", "2026-12-31"]
    y-axis "stars" 180 --> 193
    line [192, 182, 181, 182, 182]
```

2026-12-01 192 → 2026-12-31 182（-10）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-28 · 置信度 high · 依据 README sha `75a7857e872b` · [字段定义](../../DATASET.md)*
