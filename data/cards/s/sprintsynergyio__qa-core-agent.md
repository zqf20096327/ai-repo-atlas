# sprintsynergyio/qa-core-agent

⭐ 27 · TypeScript · MIT · 推送 2026-12-16 · [GitHub](https://github.com/sprintsynergyio/qa-core-agent) · [官网](https://sprintsynergy.com) · 组织维护

**给 Web 开发者自动探索页面并生成已通过验证的 Playwright 测试套件**

基于 Claude 与 Playwright 的命令行 agent 工具，提供 explore、generate、heal、design 四个命令：浏览器实测后生成含 Page Object Model 的测试套件、按需求文档生成规格与测试计划、修复失效选择器。采用五阶段流水线（Planner/Explorer/Critic/重放/稳定性迭代），测试在保存前须通过五次独立浏览器执行；含选择器级联、axe 无障碍扫描、按站点记忆缓存与默认 $2 成本上限。需 ANTHROPIC_API_KEY，git clone 后经 setup.sh 安装。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 五阶段流水线：场景须通过一次探索、一次重放、三次稳定性重跑后才写入文件
- 四命令：explore/generate/heal/design，输出含 Page Object Model 框架
- axe 无障碍扫描（WCAG 2 A/AA）与 @axe-core/playwright 自动注入检查
- 按主机记忆缓存与 QA_CORE_COST_CEILING 成本上限（默认 $2）

## 适用场景

- 为 Web 应用自动生成可运行的 Playwright 回归测试
- 页面改版后自动修复失效的选择器
- 从需求文档生成测试计划与手动用例

## 场景标签

`浏览器自动化` `编码 Agent` · 领域:效率与自动化

## 证据(README 行号)

> L5: QA-Core is an AI agent that opens a real browser, explores your app, reviews its own work, and writes a Playwright t
> L17: QA-Core exposes four commands. Each one solves a different problem in testing.
> L34: * The **Planner** uses Haiku to read one page snapshot and write a numbered scenario list.

## 星数曲线

```mermaid
xychart-beta
    title "sprintsynergyio/qa-core-agent 星数(近 3 点)"
    x-axis ["2026-11-23", "2026-12-10", "2026-12-22"]
    y-axis "stars" 25 --> 28
    line [26, 27, 27]
```

2026-11-23 26 → 2026-12-22 27（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 mid · 依据 README sha `cf69f9395eb2` · [字段定义](../../DATASET.md)*
