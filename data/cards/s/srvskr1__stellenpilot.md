# srvskr1/stellenpilot

⭐ 22 · Python · MIT · 推送 2026-12-26 · [GitHub](https://github.com/srvskr1/stellenpilot) · [官网](https://stellenpilot.dev) · 个人维护

**面向德国求职者的本地 AI 岗位匹配与求职分析平台**

整合 7 个职位板与约 200 个公司招聘页的采集，对每个岗位按 CV 打 0-100 匹配分，为高分岗位生成 Word/PDF 格式 CV 与求职信（truth guard 拒绝 CV 不支持的句子），并通过 Gmail 跟进申请进度。1.0.0 提供求职分析仪表盘：offer 时间预测、技能升降趋势、For you 排序与回复率区间，四个模型在本机运行。产品不代为投递、不联系公司，界面支持英语与德语。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 内置 AI 在本机运行，CV 数据不离开电脑
- truth guard 拒绝 CV 不支持的表述，评分附带真实差距
- 采集 7 个职位板加约 200 个公司招聘页，识别岗位德语等级要求
- 内置 AI 可切换为 Ollama 或 Claude/OpenAI

## 适用场景

- 每天自动收集新岗位并按我的 CV 打匹配分
- 为目标岗位生成只写真实经历的 CV 和求职信
- 查看求职漏斗数据，找出补哪个技能能解锁最多匹配
- 准备面试材料与模拟面试

## 场景标签

 · 领域:求职/招聘工具

## 证据(README 行号)

> L5: Job analytics and AI job matching in one platform. Its agents find the jobs that fit you, show why your CV misses th
> L47: How it works: collect from 7 job boards and 200 company sites, score every job 0 to 100, write a CV and cover lette

## 星数曲线

```mermaid
xychart-beta
    title "srvskr1/stellenpilot 星数(近 9 点)"
    x-axis ["2026-11-30", "2026-12-02", "2026-12-03", "2026-12-07", "2026-12-16", "2026-12-18", "2026-12-21", "2026-12-26", "2026-12-29"]
    y-axis "stars" 13 --> 23
    line [14, 15, 17, 18, 19, 20, 21, 22, 22]
```

2026-11-30 14 → 2026-12-29 22（+8）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-28 · 置信度 high · 依据 README sha `8e9e245ac3ef` · [字段定义](../../DATASET.md)*
