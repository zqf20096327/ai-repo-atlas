# words-with-agents/vite-doctor

⭐ 40 · TypeScript · MIT · 推送 2026-12-25 · [GitHub](https://github.com/words-with-agents/vite-doctor) · [官网](https://vite-doctor.wordswithagents.com) · 个人维护

**检测 Vite/Nuxt/Vue/Nitro/H3 框架 bug 并供编码 agent 修复**

面向 Nuxt、Vue、Vite、Nitro、H3 项目的框架级诊断工具：读取应用代码、配置、已安装依赖与服务器处理器，跟随框架实际加载的运行时版本，按依赖自动激活 Rule Packs，输出含 Diagnostic Code、文件位置、原因与修复方式的报告。支持 --format text/json/sarif/agent 四种输出格式，提供 Nuxt 模块与 Vite 插件两种接入方式，另有 migrate 命令列出迁移 Nuxt 5/Nitro 3/H3 v2 所需变更。可由编码 agent 消费其报告执行修复，也可开发者手动运行；无配置文件即可使用。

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

- 输出含 Diagnostic Code、文件行范围、原因与修复的报告
- 按项目依赖自动激活 Rule Packs，支持 --changed/--rules/--strict/--fix
- 提供 Nuxt 模块与 Vite doctor() 插件接入，及 CI 脚本用法
- llms.txt 供 agent 索引全部 Rule 与 Diagnostic 文档页

## 适用场景

- 在 CI 中构建前运行框架诊断并阻断告警
- 让 Claude Code/Cursor 等编码 agent 读取报告自动修复问题
- 评估项目迁移到 Nuxt 5、Nitro 3 或 H3 v2 的变更清单
- 库作者通过 Extensions 发布自有规则

## 场景标签

 · 领域:开发者工具/代码诊断

## 证据(README 行号)

> L8: Vite Doctor catches the framework bugs a generic linter and an AI agent miss in Nuxt, Vue, Vite, Nitro, and H3 proje
> L14: From the project root, with dependencies installed, paste this prompt into Claude Code, Cursor, or Codex:

## 星数曲线

```mermaid
xychart-beta
    title "words-with-agents/vite-doctor 星数(近 5 点)"
    x-axis ["2026-12-02", "2026-12-03", "2026-12-17", "2026-12-25", "2026-12-26"]
    y-axis "stars" 35 --> 42
    line [36, 37, 41, 40, 40]
```

2026-12-02 36 → 2026-12-26 40（+4）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-20 · 置信度 high · 依据 README sha `46cd528ee1f3` · [字段定义](../../DATASET.md)*
