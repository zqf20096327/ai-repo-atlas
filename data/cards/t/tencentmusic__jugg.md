# tencentmusic/jugg

⭐ 623 · Java · NOASSERTION · 推送 2026-12-31 · [GitHub](https://github.com/tencentmusic/jugg) · [官网](https://tencentmusic.github.io/jugg/) · 组织维护 · 中文 README

**给 Android 开发者的秒级增量编译与热重载工具，支持 AI Agent 循环**

腾讯音乐工程团队开源的 Android 增量构建与部署工具，提供独立 CLI、AI Agent Skills 和 Android Studio / IntelliJ IDEA 插件三种形态。复用最近一次 Gradle 构建的可信产物，只编译当前改动及其影响范围，通过直接调用 Java、Kotlin、D8 和定制 AAPT2 跳过 Gradle 启动开销，实现秒级部署；增量路径外的改动自动回退 Gradle 并刷新基线，无需修改构建脚本。内置 DataBinding、ViewBinding 等注解处理器支持，不支持 Room/Hilt 等默认扩展与字节码插桩。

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

- 复用 Gradle 基线产物，秒级增量编译并热重载/热修复/增量 APK 部署
- 独立 CLI + MCP + Agent Skills，可接入 AI 编码代理的编辑-编译-部署-验证循环
- 支持 Java/Kotlin 混编、Compose、KMP、多设备与 Dynamic Feature
- 增量路径外改动自动回退 Gradle，可随时切回原生构建

## 适用场景

- 大型 Android 工程日常开发中替代逐次完整 Gradle 构建加快调试循环
- 让 AI 编码代理自动完成改代码到设备验证的闭环
- 通过 IDE 插件的 Jugg Run Configuration 管理增量构建与部署

## 场景标签

 · 领域:开发者工具/构建加速

## 证据(README 行号)

> L10: Jugg is an open-source incremental build and deployment tool from the Tencent Music engineering team, available as 
> L45: Jugg does not replace Gradle—after a baseline build, it skips unrelated Gradle startup and configuration overhead b

## 星数曲线

```mermaid
xychart-beta
    title "tencentmusic/jugg 星数(近 17 点)"
    x-axis ["2026-12-04", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-27", "2026-12-31", "2027-01-01", "2027-01-02"]
    y-axis "stars" 597 --> 625
    line [599, 602, 604, 606, 608, 610, 611, 613, 614, 615, 616, 617, 618, 619, 622, 623, 623]
```

2026-12-04 599 → 2027-01-02 623（+24）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-01 · 置信度 high · 依据 README sha `c6286e15c972` · [字段定义](../../DATASET.md)*
