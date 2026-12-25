# willcoliveira/qualiow-exploratory-testing-skills

⭐ 19 · TypeScript · MIT · 推送 2026-12-22 · [GitHub](https://github.com/willcoliveira/qualiow-exploratory-testing-skills) · [官网](https://www.npmjs.com/package/qualiow-exploratory-testing) · 个人维护

**给开发者的 Claude Code 探索式 AI 测试插件，产出可验证的 bug 报告**

以 Claude Code 插件与 npm 包形式分发的探索式测试工具集：把 Web 应用、iOS/Android 应用或 API 作为目标，由 Claude 以启发式驱动的会话执行探索并撰写 bug 报告；完整会话中由第二个对抗性 judge agent 独立复现尝试反驳每条发现，未被验证的标记为 Unverified。Web 路径基于 Playwright，移动端基于 Maestro，后端路径支持 AC 追溯矩阵；CLI 负责项目初始化、配置校验、会话管理与报告导出，探索会话本身在 Claude Code 内运行。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 对抗性 judge agent 在独立浏览器会话中尝试反驳每条候选 bug
- 覆盖率由磁盘上的证据计算得出（qualiow session level），非模型自报
- 三类测试面：Web（Playwright）、iOS/Android 模拟器（Maestro）、无 UI 的后端 AC 验证
- CLI 与模型职责分离：固定契约工作走 CLI，判断类工作留在模型侧

## 适用场景

- 让 AI 以探索式会话测试我的 Web 应用并产出 bug 报告
- 对无 UI 的后端 API 做验收标准的追溯验证
- 在 Claude Code 内对 iOS/Android 模拟器中的原生应用做探索测试

## 场景标签

`浏览器自动化` · 领域:效率与自动化

## 证据(README 行号)

> L10: Point it at a web app, an iOS/Android app or an API. Claude explores it the way a Principal QA
> L13: ships. No test scripts, no framework.
> L146: listing, report export. **The exploratory sessions themselves run inside Claude Code**, not

## 星数曲线

```mermaid
xychart-beta
    title "willcoliveira/qualiow-exploratory-testing-skills 星数(近 7 点)"
    x-axis ["2026-11-26", "2026-11-28", "2026-12-03", "2026-12-14", "2026-12-19", "2026-12-24", "2026-12-25"]
    y-axis "stars" 15 --> 20
    line [16, 17, 18, 19, 18, 19, 19]
```

2026-11-26 16 → 2026-12-25 19（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-21 · 置信度 high · 依据 README sha `0b25eb6c87c4` · [字段定义](../../DATASET.md)*
