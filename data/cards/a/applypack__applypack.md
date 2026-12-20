# applypack/applypack

⭐ 41 · TypeScript · MIT · 推送 2026-12-19 · [GitHub](https://github.com/applypack/applypack) · [官网](https://applypack.dev) · 个人维护

**求职者的自托管 AI 求职台：找职位、验真伪、改简历、写求职信**

自托管的求职流程控制台：定时抓取 34 类职位源（12 家 ATS、聚合器、国家板、RSS），先用免费规则过滤，再由 AI 分类器按技术栈/资历/薪资打分，并做真实性核查（合法/可疑/虚假）输出证据；对简历给出不可粉饰的评分、一键应用改写并导出 .docx/.pdf，基于已确认事实生成求职信（事实门校验），应用进度以看板追踪。数据存于自带 Postgres；7 个可切换 AI 后端并自动故障转移；MIT，无遥测；未启动提交，永不代投。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 34 类职位源每小时抓取，AI 分类器每次调用可为最多 8 个搜索打分
- 职位真实性核查输出 legit/suspicious/fake 判定与证据链接
- 简历评分由单元测试代码基于模型标注的事实计算，防止夸大
- 7 个 AI 后端可排序，出错自动切换下一个引擎

## 适用场景

- 定时监控指定公司与职位板，仅在命中阈值时推送 Telegram/Discord 提醒
- 针对某个职位 JD 补齐简历关键词并导出带标记的 .docx
- 从已确认的工作记录生成面试问题与可答要点
- 用看板统一追踪投递进度与静默两周的申请

## 场景标签

`AI 写作` `工作流自动化` · 领域:效率与自动化

## 证据(README 行号)

> L8: and tracks the application. Built for software engineers. Bring the AI
> L56: - **🧠 A classifier with rules that burned me.** AI reads the full
> L128: AI engines with automatic failover, untrusted-text markers around every

## 星数曲线

```mermaid
xychart-beta
    title "applypack/applypack 星数(近 9 点)"
    x-axis ["2026-11-21", "2026-11-22", "2026-11-25", "2026-11-27", "2026-11-29", "2026-12-12", "2026-12-13", "2026-12-19", "2026-12-20"]
    y-axis "stars" 31 --> 42
    line [32, 33, 34, 35, 36, 39, 40, 41, 41]
```

2026-11-21 32 → 2026-12-20 41（+9）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-20 · 置信度 high · 依据 README sha `4ed852390b24` · [字段定义](../../DATASET.md)*
