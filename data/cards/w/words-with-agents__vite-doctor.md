# words-with-agents/vite-doctor

⭐ 41 · TypeScript · MIT · 推送 2026-12-31 · [GitHub](https://github.com/words-with-agents/vite-doctor) · [官网](https://vite-doctor.wordswithagents.com) · 组织维护

**给 Nuxt/Vue/Vite 项目排查框架级 bug 并生成 agent 可执行的修复报告**

面向 Nuxt、Vue、Vite、Nitro、H3 项目的诊断工具：读取应用代码、配置、已安装依赖与 server handlers，按框架实际加载的运行时版本激活 Rule Packs，输出 348 项诊断（Diagnostic Code、文件与行区间、原因、修复建议），支持 text/json/sarif/agent 四种输出格式。可经 npx 直接运行、作为 Vite 插件或 Nuxt 模块接入，并提供 migrate 子命令列出框架迁移所需变更而不改写项目；扩展机制允许库作者以 createRule/defineRulePack 自定义规则。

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
- 输出含 Diagnostic Code、文件区间与修复建议的 agent 报告，并提供 llms.txt 供 agent 检索文档
- 支持 --changed/--rules/--strict/--fix 等运行方式与 text/json/sarif/agent 四种格式
- migrate 子命令列出 Nuxt 5/Nitro 3/H3 v2 迁移所需变更且不改写项目

## 适用场景

- 在 Nuxt/Vue 项目中排查通用 linter 覆盖不到的框架级 bug
- 让编码代理读取诊断报告并按建议自动修复后复跑验证
- 在 CI 构建前运行诊断检查
- 评估 Nuxt 5/Nitro 3/H3 v2 迁移所需的源码与配置变更

## 场景标签

`代码审查` · 领域:编码与开发

## 证据(README 行号)

> L8: Vite Doctor catches the framework bugs a generic linter and an AI agent miss in Nuxt, Vue, Vite, Nitro, and H3 proje
> L35: When a coding agent runs it, Doctor prints the agent report: Diagnostics grouped by code, severity, and confidence,

## 星数曲线

```mermaid
xychart-beta
    title "words-with-agents/vite-doctor 星数(近 5 点)"
    x-axis ["2026-12-04", "2026-12-17", "2026-12-25", "2027-01-01", "2027-01-02"]
    y-axis "stars" 36 --> 42
    line [37, 41, 40, 41, 41]
```

2026-12-04 37 → 2027-01-02 41（+4）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-01 · 置信度 high · 依据 README sha `f630fbc66770` · [字段定义](../../DATASET.md)*
