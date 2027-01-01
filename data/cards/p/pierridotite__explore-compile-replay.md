# pierridotite/explore-compile-replay

⭐ 16 · TypeScript · Apache-2.0 · 推送 2026-12-21 · [GitHub](https://github.com/pierridotite/explore-compile-replay) · [官网](https://pierridotite.github.io/explore-compile-replay/) · 个人维护 · 中文 README

**把 agent 的一次探索编译成无模型 CI 回放的测试模式与契约**

ECR 是一个确定性 agent 测试模式与开放契约：agent 按角色探索应用一次，动作与检查被记录为类型化 trace，编译为标准测试文件（当前移动端编译为 Maestro flow），在 CI 中无模型、无 token 回放且判定确定。应用变更时由 agent 提议修补动作，有界 repair 只允许改定位方式、不允许削弱检查。附带 ecr 命令（validate/compile/replay/repair/diff/conformance）、参考适配器、JSON Schema 规范与合规性检查套件。需 Node 22.18+ 与 pnpm，从源码克隆运行，尚无 npm 包，暂不支持 iOS。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- trace 编译为独立运行的标准测试文件，回放不调用模型
- 七条法则（确定性、保真、可溯源、无模型等）与逐条合规检查套件
- 有界修复：只改失败步骤的定位，不移除或削弱任何检查
- 规范含 JSON Schema 格式的 trace 格式与适配器契约，可被第三方实现

## 适用场景

- 把 agent 探索发现的行为回归固化为 CI 中可重复运行的测试
- 在应用文本或结构变更后对既有测试做受约束的自动修补
- 为自研应用编写安全类回归测试（越权访问、未付费页面等）

## 场景标签

`浏览器自动化` · 领域:效率与自动化

## 证据(README 行号)

> L21:  Explore once with an agent. The trace is compiled to a test file that runs without ECR and is replayed in CI with 
> L92: ECR is meant to be a standard that anyone can implement, not one tool.
> L106: |L4|No model|Compiling and replaying call no model|

## 星数曲线

```mermaid
xychart-beta
    title "pierridotite/explore-compile-replay 星数(近 8 点)"
    x-axis ["2026-12-03", "2026-12-04", "2026-12-10", "2026-12-17", "2026-12-19", "2026-12-30", "2026-12-31", "2027-01-01"]
    y-axis "stars" 8 --> 17
    line [9, 10, 11, 12, 13, 15, 16, 16]
```

2026-12-03 9 → 2027-01-01 16（+7）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-29 · 置信度 mid · 依据 README sha `6a93823d98ff` · [字段定义](../../DATASET.md)*
