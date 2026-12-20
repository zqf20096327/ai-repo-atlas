# TestSprite/testsprite-cli

⭐ 5,214 · TypeScript · Apache-2.0 · 推送 2026-12-14 · [GitHub](https://github.com/TestSprite/testsprite-cli) · [官网](https://www.testsprite.com) · 组织维护

**给编码 agent 与开发者做自动化测试的官方 CLI**

TestSprite AI 测试平台的官方命令行工具：面向在终端或 CI 中工作的开发者与编码 agent，针对线上运行的真实前端/API 执行云端测试，而非 mock。核心工作流为 plan→apply→run→result get→fix 循环：agent 提议测试计划、保存、运行并读取结构化 JSON 结果（含失败步骤、原因与修复建议、截图等证据）；`setup` 会向检测到的编码 agent 安装 skill 文件。测试在云端运行，本地环境通过隧道接入。依赖 Node.js 20.19+/22.13+/24+，0.16 及以下版本将于 2027-01-15 停止工作。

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

- plan→apply→run→result get→fix→run 的测试闭环，覆盖结果持久累积
- 面向 agent 的结构化输出：稳定 JSON 契约、可预测退出码、--dry-run
- testsprite setup 为检测到的编码 agent 安装现成 skill 文件
- GitHub Actions PR 门禁，支持 JUnit 报告与::error::注解

## 适用场景

- 让编码 agent 在改完代码后自动验证未破坏既有功能
- 把 PR 测试门禁接入 GitHub Actions 或其他 CI
- 通过隧道对本地开发环境执行云端 E2E 测试

## 场景标签

`浏览器自动化` · 领域:效率与自动化

## 证据(README 行号)

> L33: TestSprite is the AI testing platform 100,000+ teams use to test their software, frontend and backend — in the clou
> L35: It puts that platform in your coding agent's hands: the agent verifies every behavior it ships, and what broke come

## 星数曲线

```mermaid
xychart-beta
    title "TestSprite/testsprite-cli 星数(近 25 点)"
    x-axis ["2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20"]
    y-axis "stars" 5195 --> 5273
    line [5201, 5209, 5217, 5222, 5228, 5229, 5233, 5235, 5238, 5239, 5240, 5245, 5250, 5253, 5256, 5260, 5262, 5264, 5266, 5267, 5203, 5206, 5207, 5209, 5214]
```

2026-11-21 5,201 → 2026-12-20 5,214（+13）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-12 · 置信度 high · 依据 README sha `523411622f09` · [字段定义](../../DATASET.md)*
