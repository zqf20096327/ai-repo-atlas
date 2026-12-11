# TestSprite/testsprite-cli

⭐ 5,260 · TypeScript · Apache-2.0 · 推送 2026-12-09 · [GitHub](https://github.com/TestSprite/testsprite-cli) · [官网](https://www.testsprite.com) · 组织维护

**供开发者与编码 agent 使用的终端自动化测试 CLI**

TestSprite 云端测试平台的官方 CLI：在终端或 CI 中对在线运行的前端/后端产品执行自动化测试，agent 生成测试计划、执行后返回单条结果（失败步骤、原因与修复建议）并附截图、视频等证据。通过 npm 全局安装，需 Node.js 20.19+ 及 workspace API key；测试在云端 runner 执行，本地环境经隧道接入。测试以 JSON 契约输出，退出码可作 CI 判定。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- plan → apply → run → result get 的测试闭环，每次通过结果累积为持久套件
- 面向 agent 的输出契约：runId/resultId、稳定 --output json 与可预测退出码
- testsprite setup 自动为检测到的编码 agent 安装技能文件
- CI 集成：GitHub Actions PR 门控、JUnit 报告、--dry-run 预检

## 适用场景

- 让编码 agent 在提交代码后自动验证行为是否破坏既有功能
- 在 CI 中以测试结果作为 PR 合入门控
- 对本地起的前端应用（如 localhost:3000）运行云端测试

## 场景标签

`浏览器自动化` · 领域:效率与自动化

## 证据(README 行号)

> L33: TestSprite is the AI testing platform 100,000+ teams use to test their software, frontend and backend — in the clou
> L35: It puts that platform in your coding agent's hands: the agent verifies every behavior it ships, and what broke come
> L122: - 🔌 **One command to onboard your agent.** `testsprite setup` drops ready-made skill files into your repo — for th

## 星数曲线

```mermaid
xychart-beta
    title "TestSprite/testsprite-cli 星数(近 25 点)"
    x-axis ["2026-11-12", "2026-11-13", "2026-11-14", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-09", "2026-12-10", "2026-12-11"]
    y-axis "stars" 5165 --> 5268
    line [5173, 5176, 5178, 5179, 5183, 5186, 5187, 5188, 5201, 5209, 5217, 5222, 5228, 5229, 5233, 5235, 5238, 5239, 5240, 5245, 5250, 5253, 5256, 5260, 5260]
```

2026-11-12 5,173 → 2026-12-11 5,260（+87）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-11 · 置信度 high · 依据 README sha `ff4383bc6e51` · [字段定义](../../DATASET.md)*
