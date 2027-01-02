# abdallahyassein-dev/edgix

⭐ 12 · Dart · MIT · 推送 2026-12-27 · [GitHub](https://github.com/abdallahyassein-dev/edgix) · [官网](https://pub.dev/packages/edgix) · 个人维护

**Flutter 端上个性化引擎：本地学习并重排首页卡片**

面向 Flutter 开发者的端上自适应 UI 引擎：通过 Discounted LinUCB 在本地对首页卡片、快捷操作和分类进行排序，捕获时间、滚动速度、会话深度等上下文信号并按点击、忽略、快速返回等反馈在线更新模型参数。全程离线运行，无服务器、无外部依赖、不收集 PII；提供 EdgixSlot 组件、影子预热、防布局抖动守卫、A/B 对照模式、调试面板与本地持久化存储适配器。安装通过 flutter pub add，附带 Web 演示与示例工程。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- Discounted LinUCB 本地上下文学习，支持 discountGamma 遗忘因子
- 零依赖纯 Dart 核心，可脱离 Flutter 无头运行
- 影子预热、固定卡片、单卡探索等 UX 守卫机制
- 内置 A/B 对照评估与零 PII 遥测事件

## 适用场景

- 按用户时段习惯动态重排外卖或电商首页卡片
- 在不发送用户数据的前提下实现本地个性化推荐排序
- 对个性化与静态布局做 A/B 对比评估

## 场景标签

`推荐系统` · 领域:学习与行业

## 证据(README 行号)

> L3: On-device UI personalization and recommendation engine for Flutter — dynamically reorders home cards, quick actions,
> L38: 2. **Score Locally:** `LinUcbPolicy` computes UCB scores (`θᵀx + α·√max(0, xᵀA⁻¹x)`) using zero-allocation `Float64
> L45: - **Discounted LinUCB (`LinUcbPolicy`):** Learns context-dependent preferences (e.g., morning coffee vs. evening of

## 星数曲线

```mermaid
xychart-beta
    title "abdallahyassein-dev/edgix 星数(近 4 点)"
    x-axis ["2026-12-26", "2026-12-27", "2026-12-30", "2027-01-02"]
    y-axis "stars" 4 --> 13
    line [5, 11, 12, 12]
```

2026-12-26 5 → 2027-01-02 12（+7）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 high · 依据 README sha `d07cd646a2bd` · [字段定义](../../DATASET.md)*
