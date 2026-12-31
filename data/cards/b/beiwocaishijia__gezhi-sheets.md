# beiwocaishijia/gezhi-sheets

⭐ 610 · JavaScript · MIT · 推送 2026-12-11 · [GitHub](https://github.com/beiwocaishijia/gezhi-sheets) · [官网](https://beiwocaishijia.github.io/gezhi-sheets/) · 个人维护 · 中文 README

**本地 AI 表格助手：选区说话，AI 提取整理计算后确认写入**

面向表格处理场景的本地工作台：用户选中数据范围后用自然语言描述需求，模型生成预览，用户确认后写入表格，支持一次撤销。核心能力包括批量填列、文字转表、数据整理、表格问答、公式助手与排序标黄等表格操作。接入 GLM、Kimi、豆包、DeepSeek、Qwen 五家厂商，API Key 经 Windows DPAPI 加密，数据保存在本机。限制为每表 1000 行 100 列、每簿 20 张表、导入上限 10MB，首版不含账号与多人协作，仅支持 Windows。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 生成预览→确认应用→一次撤销的表格修改流程
- 可保存复用的 AI 流程（最多 8 步，支持导入导出 JSON）
- 五家厂商适配器，独立 API Key 与模型配置
- 受限查询计划由程序执行统计，支持 PNG 与离线 HTML 报告导出

## 适用场景

- 把客户留言批量提取为需求类别和摘要列
- 把文字订单整理成结构化表格记录
- 按供应商汇总采购金额生成分析报告
- 用中文描述公式逐行试算金额

## 场景标签

`数据分析` · 领域:效率与自动化

## 证据(README 行号)

> L7: 选中数据，说出需求。让 AI 提取、整理和计算，再由你确认写入。
> L88: **GLM · Kimi · 豆包 · DeepSeek · Qwen 千问**
> L92: |厂商|接入方式|

## 星数曲线

```mermaid
xychart-beta
    title "beiwocaishijia/gezhi-sheets 星数(近 5 点)"
    x-axis ["2026-12-02", "2026-12-03", "2026-12-16", "2026-12-22", "2026-12-31"]
    y-axis "stars" 605 --> 611
    line [606, 607, 608, 610, 610]
```

2026-12-02 606 → 2026-12-31 610（+4）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-13 · 置信度 high · 依据 README sha `222e2636c6ac` · [字段定义](../../DATASET.md)*
