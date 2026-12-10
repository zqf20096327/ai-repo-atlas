# tencentmusic/jugg

⭐ 604 · Java · NOASSERTION · 推送 2026-12-09 · [GitHub](https://github.com/tencentmusic/jugg) · [官网](https://tencentmusic.github.io/jugg/) · 组织维护 · 中文 README

**Android 开发者的秒级增量编译与热重载 IDE 插件**

腾讯音乐工程团队开源的 Android Studio 插件，通过复用最近一次 Gradle 全量构建作为基线、仅编译当前变更及其传递影响，将日常迭代的编译部署缩短到秒级。以 JVMTI 实现运行中进程的零重启热重载，代码替换不适用时回退到 Hot Fix；变更超出增量路径时自动回退 Gradle 并重建基线。不修改 Gradle 脚本、无需集成 SDK，与原生 Run Configuration 独立共存。另有 MCP server、CLI 与 Agent Skill 支持自动化开发循环。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | NOASSERTION |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 3 秒级增量部署，基于 Gradle 基线的变更影响分析
- JVMTI 热重载与 Hot Fix 回退机制，超范围变更自动回退 Gradle
- 零侵入：不改 Gradle 脚本、不需 SDK 集成，与原生运行配置共存
- 内置 MCP server、CLI 与 jugg-android-dev-loop Agent Skill

## 适用场景

- Android 大型工程日常迭代中跳过冗长 Gradle 构建
- 修改代码或资源后秒级刷新真机/模拟器查看效果
- 让 AI Agent 自动执行编辑-编译-部署-验证循环

## 场景标签

 · 领域:开发工具/Android 构建优化

## 证据(README 行号)

> L19: **Jugg** is an open-source **Android Studio plugin** developed by the Tencent Music engineering team designed for *
> L37: - 🤖 **AI Agent & CLI Integration**: Built-in MCP server, CLI, and Agent Skills (`jugg-android-dev-loop`) to automat

## 星数曲线

```mermaid
xychart-beta
    title "tencentmusic/jugg 星数(近 4 点)"
    x-axis ["2026-12-03", "2026-12-04", "2026-12-09", "2026-12-10"]
    y-axis "stars" 594 --> 605
    line [595, 599, 602, 604]
```

2026-12-03 595 → 2026-12-10 604（+9）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-03 · 置信度 high · 依据 README sha `467316436989` · [字段定义](../../DATASET.md)*
