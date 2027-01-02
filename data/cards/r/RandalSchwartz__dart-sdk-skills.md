# RandalSchwartz/dart-sdk-skills

⭐ 43 · Dart · MIT · 推送 2026-12-24 · [GitHub](https://github.com/RandalSchwartz/dart-sdk-skills) · 个人维护

**为 AI 编码代理提供 Dart/Flutter SDK 版本与迁移知识技能**

以 agent skills 形式打包的 Dart 与 Flutter SDK 参考资料库，包含两个顶层技能：dart-sdk-changelog（语言特性、实验性标志、静态元编程、minSdk 查找、遗留代码迁移）与 flutter-sdk-changelog（widget 弃用替换、Material 2→3 迁移、框架与 SDK 版本映射）。目标是弥补 LLM 训练截止时间造成的版本知识缺口，供 Claude Code、Cursor 等 AI 编码代理安装使用。提供 npx/skills CLI 一键安装及手动 clone 方式，附 AGENTS.md 供代理维护更新。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-knowledge` | 知识聚合/清单类 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 两个顶层技能：dart-sdk-changelog 与 flutter-sdk-changelog
- Dart 1.x/Flutter 1.0 到现代版本的遗留代码迁移 runbook
- 语言特性最低 SDK 版本矩阵与 widget 替换对照表
- 支持 npx skills、Dart skills CLI 及手动安装

## 适用场景

- 让 AI 编码代理写出符合目标 SDK 版本的 Dart/Flutter 语法
- 查找 widget/API 弃用后的现代替代写法
- 迁移 Dart 1.x 或旧版 Flutter 遗留项目到现代版本
- 查询某语言特性所需的最低 SDK 版本

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L6: Authoritative, version-by-version agent skills for the **Dart & Flutter SDKs**: language features, core APIs, experi
> L8: Designed to bridge LLM training cutoff gaps, ensuring AI coding agents (Claude Code, Google Antigravity, OpenAI Code

## 星数曲线

```mermaid
xychart-beta
    title "RandalSchwartz/dart-sdk-skills 星数(近 6 点)"
    x-axis ["2026-12-04", "2026-12-13", "2026-12-14", "2026-12-26", "2027-01-01", "2027-01-02"]
    y-axis "stars" 34 --> 44
    line [35, 37, 39, 42, 43, 43]
```

2026-12-04 35 → 2027-01-02 43（+8）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-08 · 置信度 high · 依据 README sha `cff28698ce28` · [字段定义](../../DATASET.md)*
