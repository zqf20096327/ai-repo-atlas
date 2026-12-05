# words-with-agents/vite-doctor

⭐ 37 · TypeScript · MIT · 推送 2026-12-04 · [GitHub](https://github.com/words-with-agents/vite-doctor) · [官网](https://vite-doctor.onmax.me) · 组织维护

**检测 Nuxt/Vue/Vite 项目中 AI agent 交付的框架级 bug**

面向 Nuxt、Vue、Nitro、H3 与 Vite 项目的诊断 CLI：读取应用代码、构建配置、项目元数据与 server handlers，在代码评审前发现框架 bug；通过解析已安装的运行时依赖图，选择与实际加载版本匹配的诊断规则。支持按 preset、单条规则或框架覆盖运行，支持 --changed/--since 增量检查，CI 中以 package script 形式接入。非交互环境下识别 coding-agent 运行时并输出含修复建议与重跑命令模板的 agent 报告，另支持 text/json/sarif 格式。通过扩展入口（createRule/defineRulePack 等）供库作者自定义规则包。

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

- 解析已安装 Nuxt/Nitro/H3 运行时图，按实际加载版本选取诊断规则
- 针对 coding-agent 输出含 remediation 与 commandArgs 的 agent 报告，可无 shell 执行
- migrate 子命令对迁移做分级暂存报告，不直接改写项目
- 无需配置文件即可按项目依赖自动激活 Rule Pack，支持 JSON/TS 配置与 Vite/Nuxt 插件接入

## 适用场景

- 在 CI 构建前拦截 AI agent 提交的框架用法错误
- 大版本升级（如 nuxt@5、nitro@3、h3@2）前预检迁移风险
- 只检查本次改动的行，缩短反馈周期

## 场景标签

 · 领域:开发工具/前端框架诊断

## 证据(README 行号)

> L5:  Catch framework bugs AI agents miss. Diagnostics for Nuxt, Vue, Nitro, H3 and Vite.
> L41: Doctor recognizes coding-agent runtimes through Vercel's agent catalog and returns a compact agent report when outp

## 星数曲线

```mermaid
xychart-beta
    title "words-with-agents/vite-doctor 星数(近 3 点)"
    x-axis ["2026-12-02", "2026-12-03", "2026-12-05"]
    y-axis "stars" 35 --> 38
    line [36, 37, 37]
```

2026-12-02 36 → 2026-12-05 37（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-03 · 置信度 high · 依据 README sha `c79399ec053b` · [字段定义](../../DATASET.md)*
