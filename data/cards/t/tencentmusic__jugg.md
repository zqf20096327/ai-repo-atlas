# tencentmusic/jugg

⭐ 617 · Java · NOASSERTION · 推送 2026-12-23 · [GitHub](https://github.com/tencentmusic/jugg) · [官网](https://tencentmusic.github.io/jugg/) · 组织维护 · 中文 README

**Android 秒级增量编译与热部署插件，供 IDE 与 AI agent 调用**

腾讯音乐团队开源的 Android 增量构建与部署工具，以独立 CLI + AI Agent Skills（无需 IDE）和 Android Studio / IntelliJ IDEA 插件两种形态提供。复用最近一次 Gradle 基线构建的可信产物，仅编译当前改动及其影响范围，通过直接调用 Java、Kotlin、D8 与定制 AAPT2 跳过 Gradle 启动与配置开销，再选择热更新、热修复、增量 APK 或重装；增量路径外的改动自动回退 Gradle 并刷新基线，无需修改 Gradle 脚本或集成 SDK，可随时切回原生 Gradle。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 复用 Gradle 基线，仅增量编译改动及其影响（调用者/子类/内联常量）
- 支持热更新、热修复、增量 APK、多设备与 Dynamic Feature 部署
- 提供 CLI、MCP 与 Agent Skills，可被 Codex、Claude Code、Cursor 等 agent 驱动
- 支持 Java/Kotlin 混编、Compose、KMP 及 Android Test 增量

## 适用场景

- 大型 Android 工程日常改动想在数秒内部署到设备验证
- 让 AI coding agent 完成编辑-编译-部署-验证循环
- 不修改构建脚本的前提下加速增量构建，必要时回退原生 Gradle

## 场景标签

 · 领域:开发者工具/构建加速

## 证据(README 行号)

> L10: Jugg is an open-source incremental build and deployment tool from the Tencent Music engineering team, available as 
> L18: ### Option 1: Standalone CLI & AI Agent Skills (Recommended, no IDE required)
> L47: Jugg does not replace Gradle—after a baseline build, it skips unrelated Gradle startup and configuration overhead b

## 星数曲线

```mermaid
xychart-beta
    title "tencentmusic/jugg 星数(近 13 点)"
    x-axis ["2026-12-03", "2026-12-04", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-22", "2026-12-23", "2026-12-24"]
    y-axis "stars" 593 --> 619
    line [595, 599, 602, 604, 606, 608, 610, 611, 613, 614, 615, 616, 617]
```

2026-12-03 595 → 2026-12-24 617（+22）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 high · 依据 README sha `ebf231748b40` · [字段定义](../../DATASET.md)*
