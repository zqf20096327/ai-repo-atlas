# Forgta/guidance-ai

⭐ 662 · Rust · NOASSERTION · 推送 2026-12-31 · [GitHub](https://github.com/Forgta/guidance-ai) · [官网](https://forgta.github.io/guidance-ai/) · 个人维护

**制造业运营团队的 Windows SOP 编写与维护桌面应用**

面向制造业运营团队的 Windows 10/11 桌面应用，用于把草稿整理成编号步骤的标准作业程序并随流程变更持续更新。核心机制包括 Draft Editor、把段落拆分为可核查步骤的 Step Splitter、带 Clarify 标记的 Walkthrough 审阅视图、一致性检查、PDF 与分享链接发布，以及自动归档的版本审计轨迹。README 以一位食品加工厂运营负责人的访谈形式呈现使用体验，并注明非发行方官方文档。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | NOASSERTION |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- Step Splitter 将段落草稿拆分为可核查的编号步骤
- Walkthrough 审阅视图中可逐步骤添加 Clarify 标记
- Consistency Check 检查缺失的安全提示等内容
- 发布为 PDF 与分享链接，旧版本自动归档形成修订轨迹

## 适用场景

- 把 Word 文件里的流程草稿整理成车间可执行的步骤指南
- 为产线换线和卫生检查等流程维护带负责人与修订日期的 SOP
- 为审计输出干净的版本修订记录

## 场景标签

`AI 写作` · 领域:内容生成

## 证据(README 行号)

> L25: Most days start in the Draft Editor with a rough procedure someone dumped in from a Word file, and I clean it up in
> L45: |AI cleanup|best kept at defaults|
> L59: Guidance AI is a Windows desktop application; Windows 10/11 requirements and version behavior are set by the vendor

## 星数曲线

```mermaid
xychart-beta
    title "Forgta/guidance-ai 星数(近 9 点)"
    x-axis ["2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-30", "2026-12-31", "2027-01-01", "2027-01-02"]
    y-axis "stars" 0 --> 629
    line [45, 186, 266, 369, 437, 502, 560, 576, 576]
```

2026-12-24 45 → 2027-01-02 576（+531）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-24 · 置信度 mid · 依据 README sha `de3d2d413263` · [字段定义](../../DATASET.md)*
