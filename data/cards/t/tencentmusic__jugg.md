# tencentmusic/jugg

⭐ 613 · Java · NOASSERTION · 推送 2026-12-17 · [GitHub](https://github.com/tencentmusic/jugg) · [官网](https://tencentmusic.github.io/jugg/) · 组织维护 · 中文 README

**给 Android 开发者的秒级增量编译与热部署工具**

腾讯音乐开源的 Android 增量构建与部署工具，以独立 CLI + AI Agent Skills 和 Android Studio/IntelliJ IDEA 插件两种形态提供。工作原理是在完整 Gradle 构建后复用 APK、classes、依赖等产物建立基线，后续只检测变更、做影响传播分析、调用 Java/Kotlin/D8/定制 AAPT2 增量编译并部署到设备，日常小改动可在约 3 秒内上屏；构建脚本等基线输入变更时自动回退 Gradle。无需修改 Gradle 脚本或集成 SDK。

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

- 复用 Gradle 基线产物，仅编译变更及受影响代码，日常改动约 3 秒可见
- 提供 jugg CLI、MCP 服务与 Agent Skills，供 AI 编码助手驱动完整编辑-编译-部署-验证流程
- 支持 Java/Kotlin/Compose/KMP、热重载、热修复、增量 APK、多设备部署
- 覆盖 Android Studio 2021 至今、AGP 3.4–9.1、Gradle 5.4.1–9.2.1 的兼容范围

## 适用场景

- 大型 Android 代码库中避免每行改动等待完整 Gradle 构建
- 通过 Codex/Claude Code/Cursor 等 AI 编码助手完成编辑-编译-部署闭环
- Android Studio 内以 Jugg Run Configuration 日常开发，随时切回原生 Gradle 流程

## 场景标签

 · 领域:开发工具/移动端构建

## 证据(README 行号)

> L11: Jugg is an open-source incremental build and deployment tool from the Tencent Music engineering team, designed to b
> L80: Requires Python 3.7+ and JDK 11+. Installs the `jugg` standalone CLI along with skills and hooks for installed AI c
> L123: ## AI Agent Skill and CLI

## 星数曲线

```mermaid
xychart-beta
    title "tencentmusic/jugg 星数(近 9 点)"
    x-axis ["2026-12-03", "2026-12-04", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18"]
    y-axis "stars" 594 --> 614
    line [595, 599, 602, 604, 606, 608, 610, 611, 613]
```

2026-12-03 595 → 2026-12-18 613（+18）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 high · 依据 README sha `974c45f4d0d1` · [字段定义](../../DATASET.md)*
