# PIsberg/vibetags

⭐ 26 · Java · MIT · 推送 2026-12-19 · [GitHub](https://github.com/PIsberg/vibetags) · 组织维护

**Java 注解处理器：为 AI 代码工具生成护栏配置文件**

编译期 Java 注解处理器：开发者用 @AILocked、@AIPrivacy 等 44 个 SOURCE 保留期注解标注代码，执行 mvn compile 后自动为 Cursor、Claude、Codex CLI 等 29 个 AI 平台生成 46 个护栏配置文件（如 .cursorrules、CLAUDE.md），零运行时开销。支持 Maven/Gradle/kapt/KSP，提供 CI 检查模式（配置漂移时使构建失败）与 GitHub Action 保护被锁定代码。面向使用 AI 代码生成工具的 Java 开发团队，替代各自手写的分散规则文件。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 44 个注解生成覆盖 29 个 AI 平台的护栏配置文件
- 编译期生成，SOURCE 保留期注解不进入 JVM，零运行时开销
- CI 检查模式检测配置漂移，GitHub Action 拦截触碰 @AILocked 代码的 PR
- 支持 Maven、Gradle、kapt、KSP，Kotlin/Groovy 项目可用

## 适用场景

- 团队统一管理各 AI 编码工具的规则文件，避免各自手写导致不一致
- 标记支付等关键代码防止 AI 工具修改
- 标注隐私字段防止 AI 生成的代码记录敏感信息
- 在 CI 中强制护栏配置与代码注解保持同步

## 场景标签

 · 领域:开发者工具/AI 编码辅助配套

## 证据(README 行号)

> L25: **VibeTags** is a compile-time Java annotation processor that generates AI platform-specific guardrail files from s
> L221: VibeTags provides Java annotations that serve as instructions for AI code generation tools. When your project is c
> L31: `.cursorrules`, `CLAUDE.md`, and similar files are hand-edited by each developer, grow inconsistent across the team

## 星数曲线

```mermaid
xychart-beta
    title "PIsberg/vibetags 星数(近 3 点)"
    x-axis ["2026-11-22", "2026-11-29", "2026-12-21"]
    y-axis "stars" 24 --> 27
    line [25, 26, 26]
```

2026-11-22 25 → 2026-12-21 26（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-20 · 置信度 high · 依据 README sha `36a6b52752a7` · [字段定义](../../DATASET.md)*
