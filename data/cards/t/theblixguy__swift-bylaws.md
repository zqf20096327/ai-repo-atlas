# theblixguy/swift-bylaws

⭐ 58 · Swift · MIT · 推送 2026-12-24 · [GitHub](https://github.com/theblixguy/swift-bylaws) · [官网](https://theblixguy.github.io/swift-bylaws/documentation/bylaws/) · 个人维护

**Swift 架构规则检查器：供开发者与编码 agent 强制项目规范**

面向 Swift 的架构 lint 工具，用 Swift API 编写编译器无法检查的项目规则（命名约定、模块间依赖边界、文件夹布局、Package.swift 依赖与 import 一致性、格式约定等），通过 CLI 或 Swift Testing 运行，违规时报告文件与行号。CLI 支持自动修正（autocorrect）、dry-run 预览、baseline 基线记录与 --skip-tests 跳过编译。定位场景是 AI coding agent 的改动可能破坏项目规则且难以逐行审查，规则输出可供开发者与 agent 一起消费。要求 Swift 6.2+，CLI 支持 macOS 14+/Linux。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 用 Swift API 编写架构规则，经 CLI 或 Swift Testing 执行
- 检查层间依赖、文件夹布局、Package.swift 与 import 一致性、依赖循环
- CLI 支持 --autocorrect 源码修正、dry-run 预览与 baseline 基线
- 支持 SwiftPM 插件、Bazel target 与编辑器集成

## 适用场景

- 在 CI 中强制模块间依赖边界与文件夹规范
- 约束 AI coding agent 产出代码遵守项目架构规则
- 自动修正成员排序等格式约定并复检规则

## 场景标签

 · 领域:开发者工具/代码质量

## 证据(README 行号)

> L3: Bylaws is an architectural linter for Swift, built for developers and coding agents.
> L23: AI coding agents can help a team move faster, but the changes they produce can
> L28: With Bylaws, you can write your project rules using familiar Swift APIs and run

## 星数曲线

```mermaid
xychart-beta
    title "theblixguy/swift-bylaws 星数(近 7 点)"
    x-axis ["2026-11-28", "2026-12-12", "2026-12-18", "2026-12-19", "2026-12-25", "2026-12-26", "2026-12-27"]
    y-axis "stars" 52 --> 59
    line [53, 54, 55, 56, 57, 58, 58]
```

2026-11-28 53 → 2026-12-27 58（+5）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-06 · 置信度 high · 依据 README sha `6896dfbea86d` · [字段定义](../../DATASET.md)*
