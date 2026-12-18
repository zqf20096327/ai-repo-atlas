# words-with-agents/vite-doctor

⭐ 41 · TypeScript · MIT · 推送 2026-12-17 · [GitHub](https://github.com/words-with-agents/vite-doctor) · [官网](https://vite-doctor.wordswithagents.com) · 组织维护

**检测 Nuxt/Vue/Vite 项目中通用 linter 与 agent 易漏框架 bug 的 CLI**

面向 Nuxt、Vue、Vite、Nitro、H3 项目的诊断工具：读取应用代码、配置、已安装依赖与 server handlers，并跟随框架实际加载的运行时版本，输出含 Diagnostic Code、文件与行范围、原因与修复方式的报告。针对编码 agent 提供专用输出格式（text/json/sarif/agent），可作为 Nuxt 模块或 Vite 插件接入，支持 CI 集成、按 Rule/预设收窄范围、迁移检查与第三方 Rule 扩展机制。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 按项目依赖自动激活 Rule Packs，无需配置文件
- 输出面向 agent 的报告：诊断码、文件行范围、修复命令与验证方式
- migrate 子命令列出 Nuxt 5/Nitro 3/H3 v2 迁移所需变更且不重写项目
- 支持库作者通过 createRule/defineRulePack 发布扩展

## 适用场景

- 在 CI 构建前运行框架级诊断检查
- 让编码 agent 读取诊断报告并自动修复
- 评估项目向 Nuxt 5/Nitro 3/H3 v2 迁移所需的改动

## 场景标签

`代码审查` `编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L8: Vite Doctor catches the framework bugs a generic linter and an AI agent miss in Nuxt, Vue, Vite, Nitro, and H3 proje
> L29: When a coding agent runs it, Doctor prints the agent report: Diagnostics grouped by code, with remediation, Diagnos

## 星数曲线

```mermaid
xychart-beta
    title "words-with-agents/vite-doctor 星数(近 4 点)"
    x-axis ["2026-12-02", "2026-12-03", "2026-12-17", "2026-12-18"]
    y-axis "stars" 35 --> 42
    line [36, 37, 41, 41]
```

2026-12-02 36 → 2026-12-18 41（+5）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-07 · 置信度 high · 依据 README sha `9023fc2464a0` · [字段定义](../../DATASET.md)*
