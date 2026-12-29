# KITEG21/jobpilot

⭐ 17 · Python · NOASSERTION · 推送 2026-12-22 · [GitHub](https://github.com/KITEG21/jobpilot) · 个人维护

**自托管求职驾驶舱：抓取职位、AI 排序、生成简历并辅助投递**

自包含的求职管理系统：按计划运行职位抓取（portal CLI 与 no-code 来源，不消耗 token），对新职位去重并按用户档案由模型打分 0-100；为每个职位生成定制简历与求职信；用可见 Chrome 浏览器代理填表，提交前默认停下供用户确认。数据以 workspace 文件为事实源，UI（React+Vite）与 FastAPI 后端读写同一套 tracker CSV、kanban 漏斗与运行历史。要求本机具备 uv、pnpm、bun、Python，且至少配置一个 AI API key 或 PATH 上的 CLI agent。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 按计划的职位抓取与去重，抓取阶段不消耗 AI token
- 按用户档案生成 fit 分析、定制简历与求职信
- 可见 Chrome 填表，默认提交前停下并展示每个字段来源
- Assistant 聊天、Tutor 学习计划、面试准备等页面按任务选择模型并支持 fallback

## 适用场景

- 把多个招聘网站的职位搜索收敛到一个自托管面板
- 按目标岗位档案批量筛选并生成定制简历
- 浏览器代理辅助填表但保留最终提交决定权
- 用漏斗和 kanban 跟踪投递到面试的全流程

## 场景标签

`网页抓取` `AI 写作` `浏览器自动化` · 领域:效率与自动化

## 证据(README 行号)

> L20: JobPilot automates the repetitive parts of a job search and keeps you in control of the decisions:
> L24:  profile by a cheap model.
> L25: - **Prepare**: a canonical profile generates the master CV; each posting gets a fit analysis, a tailored CV and a c

## 星数曲线

```mermaid
xychart-beta
    title "KITEG21/jobpilot 星数(近 6 点)"
    x-axis ["2026-12-14", "2026-12-16", "2026-12-17", "2026-12-20", "2026-12-22", "2026-12-29"]
    y-axis "stars" 7 --> 18
    line [8, 13, 15, 16, 17, 17]
```

2026-12-14 8 → 2026-12-29 17（+9）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 mid · 依据 README sha `9bec039dc8f7` · [字段定义](../../DATASET.md)*
