# tencentmusic/jugg

⭐ 611 · Java · NOASSERTION · 推送 2026-12-14 · [GitHub](https://github.com/tencentmusic/jugg) · [官网](https://tencentmusic.github.io/jugg/) · 组织维护 · 中文 README

**Android 开发者的大仓库增量编译热重载插件，3 秒看变更**

腾讯音乐工程团队开源的 Android Studio/IntelliJ IDEA 插件，复用最近一次完整 Gradle 构建产物作为基线，跳过与本次变更无关的 Gradle 工作，直接执行变更检测、影响分析、增量编译（调用 Java、Kotlin、D8 与定制 AAPT2）和设备部署，使小型改动数秒内可见。不修改 Gradle 脚本、无需 SDK 集成，基线输入变化时可回退 Gradle 重建基线。安装方式为 Marketplace 插件或 Releases ZIP，兼容范围覆盖 AS 2021 至今、AGP 3.4–9.1、Gradle 5.4.1–9.2.1。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 复用完整 Gradle 构建产物建立增量编译基线，跳过无关 Gradle 开销
- 影响传播分析：调用、继承、内联常量与方法签名自动重编译受影响文件
- 部署支持热重载、热修复、增量 APK、多设备与失败恢复
- 提供 jugg CLI 与 jugg-android-dev-loop Agent Skill，供 AI 编码助手与脚本调用

## 适用场景

- 大 Android 仓库里改一行代码或资源后快速在设备上看到结果
- 多设备、多 APK、Dynamic Feature 场景下的增量部署
- 通过 CLI 或 Agent Skill 把编译、部署、测试、UI 自动化接入自动化工作流

## 场景标签

 · 领域:开发工具/Android 构建优化

## 证据(README 行号)

> L11: Jugg is an open-source incremental build and deployment tool from the Tencent Music engineering team, designed to b
> L85: Jugg provides the `jugg-android-dev-loop` Agent Skill and the `jugg` CLI so AI coding assistants, terminal users, a

## 星数曲线

```mermaid
xychart-beta
    title "tencentmusic/jugg 星数(近 8 点)"
    x-axis ["2026-12-03", "2026-12-04", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-15", "2026-12-16", "2026-12-17"]
    y-axis "stars" 594 --> 612
    line [595, 599, 602, 604, 606, 608, 610, 611]
```

2026-12-03 595 → 2026-12-17 611（+16）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-11 · 置信度 high · 依据 README sha `ce91125352f9` · [字段定义](../../DATASET.md)*
