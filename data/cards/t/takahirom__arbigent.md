# takahirom/arbigent

⭐ 662 · Kotlin · Apache-2.0 · 推送 2026-12-21 · [GitHub](https://github.com/takahirom/arbigent) · 个人维护

**面向 QA 与开发者的 Android/iOS/Web 应用 AI Agent 测试框架**

作者 takahirom 创建的 AI agent 测试框架，用于对移动与 Web 应用执行自动化 UI 测试。核心机制包括将复杂目标分解为相互依赖的子场景并编排执行、UI 树简化与标注截图辅助模型理解、卡屏检测与图像断言复核。提供可视化 UI 供非程序员（QA 工程师）创建场景，同时支持以 YAML/代码接口程序化执行以接入既有测试设施，并支持 Maestro YAML 复用与 MCP 服务器接入。默认使用 gpt-4.1，可配置更低价模型；成本方面 README 给出 GPT-4o 每步约 $0.005、每任务约 $0.02 的估算，并提供 shard 并行、结果缓存与回放策略降低开销。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `high` | 编译与系统依赖俱全 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 将复杂目标分解为依赖场景并由编排器管理执行流程
- UI 驱动创建场景 + YAML/代码接口执行，覆盖 QA 与工程师双工作流
- 支持 MCP 服务器扩展测试能力（装应用、查日志等）与 Maestro YAML 复用
- 提供 AI 结果缓存、回放回退与 --shard 并行执行等成本/速度机制

## 适用场景

- 用自然语言场景替代脆弱的传统 UI 自动化测试
- QA 工程师在可视化界面中创建测试，工程师在 CI 中以 YAML 执行
- 对 Android TV 等依赖 D-pad 导航的界面进行测试
- 在 AI agent 测试前用 Maestro 脚本准备登录等应用状态

## 场景标签

`浏览器自动化` `GUI 自动化` `模型评测` · 领域:效率与自动化

## 证据(README 行号)

> L23: To address these challenges, I created Arbigent, an AI agent testing framework that can break down complex tasks in
> L33: To address these issues, I aimed to create a framework that empowers users with extensive customization capabilitie
> L47:  * **UI-Driven Scenario Creation:** Allows non-programmers (e.g., QA engineers) to visually design test scenarios t

## 星数曲线

```mermaid
xychart-beta
    title "takahirom/arbigent 星数(近 9 点)"
    x-axis ["2026-11-23", "2026-11-26", "2026-12-05", "2026-12-12", "2026-12-13", "2026-12-15", "2026-12-16", "2026-12-18", "2026-12-22"]
    y-axis "stars" 656 --> 663
    line [658, 657, 658, 657, 658, 659, 661, 662, 662]
```

2026-11-23 658 → 2026-12-22 662（+4）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-14 · 置信度 high · 依据 README sha `d4cbcb404891` · [字段定义](../../DATASET.md)*
