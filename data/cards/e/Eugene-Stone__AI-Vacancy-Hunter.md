# Eugene-Stone/AI-Vacancy-Hunter

⭐ 12 · TypeScript · MIT · 推送 2026-12-24 · [GitHub](https://github.com/Eugene-Stone/AI-Vacancy-Hunter) · [官网](aivacancyhunter.com) · 个人维护

**乌克兰求职者的本地桌面工具：聚合招聘网站职位并 AI 匹配与生成求职信**

面向乌克兰求职者的 Electron 桌面应用：从 Djinni、DOU、Robota.ua、Work.ua 收集职位，去重后按用户简历由 AI 给出 MATCH/REVIEW/REJECT 评分与理由，并一键生成千字符以内的定制求职信。数据（简历、信件、密钥）留在本机，API 密钥存系统密钥库；职位收集、筛选、排序等功能无需 AI 密钥即可本地运行。macOS 与 Windows 提供安装包，源码以 pnpm 构建。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 聚合 Djinni/DOU/Robota.ua/Work.ua 职位并去重
- AI 评分输出 MATCH/REVIEW/REJECT 及 score、置信度与理由
- 本地优先：简历、信件与密钥不离开本机
- macOS（Intel/Apple Silicon）与 Windows 安装包

## 适用场景

- 把多个招聘网站的职位汇总到一个列表里统一筛选
- 让 AI 按我的简历给每个职位打匹配分并解释原因
- 为具体职位快速生成可手改的定制求职信

## 场景标签

`AI 写作` · 领域:内容生成

## 证据(README 行号)

> L29: - вакансії з Djinni, DOU, Robota.ua і Work.ua — в одному списку;
> L39: - **AI-оцінка**: MATCH / REVIEW / REJECT з причинами, score і впевненістю.
> L57: > **Можна працювати без AI-ключа.** Збір вакансій, фільтри, сортування, перевірка доступності,

## 星数曲线

```mermaid
xychart-beta
    title "Eugene-Stone/AI-Vacancy-Hunter 星数(近 4 点)"
    x-axis ["2026-12-18", "2026-12-20", "2026-12-24", "2026-12-26"]
    y-axis "stars" 9 --> 13
    line [10, 11, 12, 12]
```

2026-12-18 10 → 2026-12-26 12（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 mid · 依据 README sha `a7fb0bfafaf8` · [字段定义](../../DATASET.md)*
