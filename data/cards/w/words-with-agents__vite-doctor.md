# words-with-agents/vite-doctor

⭐ 41 · TypeScript · MIT · 推送 2026-12-19 · [GitHub](https://github.com/words-with-agents/vite-doctor) · [官网](https://vite-doctor.wordswithagents.com) · 组织维护

**给前端开发者的框架级 bug 诊断器，输出供编码 agent 执行的修复**

面向 Vite、Vue、Nuxt、Nitro、H3 项目的诊断工具：读取应用代码、配置、已安装依赖与 server handlers，跟随框架实际加载的运行时版本，产出含诊断码、文件范围、原因与修复方案的报告。无需配置文件，按项目依赖自动激活 Rule Pack；支持按改动行、单条规则或严格预设收窄检查。可作为 Nuxt 模块或 Vite 插件集成，也提供 migrate 子命令列出迁移所需改动而不重写项目，并可由库作者通过 extension API 自定义规则。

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

- 348 条框架诊断，覆盖 Nuxt/Vue/Vite/Nitro/H3
- 输出面向编码 agent 的报告（诊断码、修复、验证命令）
- 支持 text/json/sarif/agent 四种输出格式
- migrate 子命令检查 Nuxt 5/Nitro 3/H3 v2 迁移改动

## 适用场景

- 在 CI 构建前拦截框架相关 bug
- 让编码 agent 自动修复诊断出的问题
- 评估项目向 Nuxt 5/Nitro 3/H3 v2 迁移所需的改动

## 场景标签

`代码审查` · 领域:编码与开发

## 证据(README 行号)

> L8: Vite Doctor catches the framework bugs a generic linter and an AI agent miss in Nuxt, Vue, Vite, Nitro, and H3 proje
> L29: When a coding agent runs it, Doctor prints the agent report: Diagnostics grouped by code, severity, and confidence,

## 星数曲线

```mermaid
xychart-beta
    title "words-with-agents/vite-doctor 星数(近 4 点)"
    x-axis ["2026-12-02", "2026-12-03", "2026-12-17", "2026-12-19"]
    y-axis "stars" 35 --> 42
    line [36, 37, 41, 41]
```

2026-12-02 36 → 2026-12-19 41（+5）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `3142d5a0fd7f` · [字段定义](../../DATASET.md)*
