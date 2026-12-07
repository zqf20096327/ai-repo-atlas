# TestSprite/testsprite-cli

⭐ 5,253 · TypeScript · Apache-2.0 · 推送 2026-12-05 · [GitHub](https://github.com/TestSprite/testsprite-cli) · [官网](https://www.testsprite.com) · 组织维护

**给编码 agent 与开发者提供终端 AI 自动化测试的官方 CLI**

TestSprite 云测试平台的官方 CLI：在终端中对运行中的前端/后端产品执行测试，通过 project/env 管理目标、plan/apply 由平台 agent 生成并保存测试计划、run 执行并以 JSON 输出 runId/resultId 结果，result get 返回失败步骤、原因与修复建议及截图/视频证据。setup 命令向检测到的编码 agent 安装技能文件，ci init github 生成 PR 门禁。依赖 Node 20.19+，测试在云端运行，本地环境经隧道接入。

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

- plan → apply → run → result get → fix 的测试闭环，结果以稳定 JSON 契约输出
- 针对检测到的编码 agent 自动安装技能文件，使其自行驱动测试循环
- testsprite ci init github 生成 PR 门禁，支持 JUnit 报告与 --summary-file
- 支持 localhost 环境经隧道由云端 runner 测试

## 适用场景

- 让编码 agent 在改完代码后自动验证行为是否被测试覆盖
- CI 中对每个 PR 的预览部署运行测试套件作为门禁
- 从终端对 staging 或本地环境的 Web 应用执行 E2E 测试

## 场景标签

`浏览器自动化` · 领域:效率与自动化

## 证据(README 行号)

> L33: TestSprite is the AI testing platform 100,000+ teams use to test their software, frontend and backend — in the clou
> L35: It puts that platform in your coding agent's hands: the agent verifies every behavior it ships, and what broke come
> L103: |Check credentials or install coding-agent skills|`auth status`, `setup`, `skills status`|

## 星数曲线

```mermaid
xychart-beta
    title "TestSprite/testsprite-cli 星数(近 27 点)"
    x-axis ["2026-11-07", "2026-11-08", "2026-11-10", "2026-11-11", "2026-11-12", "2026-11-13", "2026-11-14", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07"]
    y-axis "stars" 4926 --> 5282
    line [4955, 5159, 5168, 5172, 5173, 5176, 5178, 5179, 5183, 5186, 5187, 5188, 5201, 5209, 5217, 5222, 5228, 5229, 5233, 5235, 5238, 5239, 5240, 5245, 5250, 5253, 5253]
```

2026-11-07 4,955 → 2026-12-07 5,253（+298）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-06 · 置信度 high · 依据 README sha `28dc1b262f65` · [字段定义](../../DATASET.md)*
