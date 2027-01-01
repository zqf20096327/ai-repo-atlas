# tencentmusic/jugg

⭐ 623 · Java · NOASSERTION · 推送 2026-12-31 · [GitHub](https://github.com/tencentmusic/jugg) · [官网](https://tencentmusic.github.io/jugg/) · 组织维护 · 中文 README

**Android 开发的秒级增量编译与热部署工具（CLI+IDE 插件）**

腾讯音乐工程团队开源的 Android 增量构建与部署工具，以独立 CLI、AI Agent Skills 和 Android Studio/IntelliJ 插件形式提供。复用最近一次 Gradle 构建的可信产物，仅编译当前改动及其影响范围（调用者、子类、内联常量），跳过 Gradle 启动与配置开销，将日常改动在数秒内部署到设备；支持热加载、热修复、增量 APK、多设备部署，改动超出增量路径时自动回退 Gradle 并刷新基线，无需修改 Gradle 脚本或集成 SDK。不用于正式商店发布与签名流程，部分注解处理器与资源删除场景不在增量路径内。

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

- CLI + AI Agent Skills + IDE 插件三种形态，安装器一键配置 Codex/Claude Code/Gemini/Cursor 等 agent 的技能与钩子
- 直接调用 Java/Kotlin/D8/定制 AAPT2 编译改动文件，跳过 Gradle 启动开销
- 支持热加载、热修复、增量 APK、多设备、Dynamic Feature 与失败恢复
- 开源前在 10+ 大型代码库验证，累计 80 万+ 次增量编译

## 适用场景

- 大型 Android 项目日常开发中秒级查看代码改动效果
- 让 AI coding agent 完成「编辑-编译-部署-验证」闭环
- 多设备并行调试与增量部署

## 场景标签

 · 领域:开发工具/移动构建

## 证据(README 行号)

> L10: Jugg is an open-source incremental build and deployment tool from the Tencent Music engineering team, available as 
> L78: - **Non-goals**: Not for production store releases or official signing pipelines (release incremental compilation i

## 星数曲线

```mermaid
xychart-beta
    title "tencentmusic/jugg 星数(近 17 点)"
    x-axis ["2026-12-03", "2026-12-04", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-27", "2026-12-31", "2027-01-01"]
    y-axis "stars" 593 --> 625
    line [595, 599, 602, 604, 606, 608, 610, 611, 613, 614, 615, 616, 617, 618, 619, 622, 623]
```

2026-12-03 595 → 2027-01-01 623（+28）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-25 · 置信度 high · 依据 README sha `cb03a8caf9e9` · [字段定义](../../DATASET.md)*
