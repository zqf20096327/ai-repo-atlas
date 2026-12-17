# sabdulmuiz/ai-job-search-agent

⭐ 5 · JavaScript · MIT · 推送 2026-12-14 · [GitHub](https://github.com/sabdulmuiz/ai-job-search-agent) · 个人维护

**基于 Claude Code 与 n8n 的求职申请自动化框架**

构建在 Claude Code 与 n8n 之上的求职申请框架：自动收集并核验职位发布，按 100 分制与代码规则打分筛选，为每个入围职位生成定制化一页 CV、250 词以内求职信与表单答案，并附第二读者核查与 ATS 上限评分。通过 Claude Code 斜杠命令执行各步骤，每天早晨自动运行；不代提交申请，发送消息须经用户批准。默认配置面向英国就业市场，含 Skilled Worker 赞助商核查，可通过文档改为其他国家。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 每日自动收集、核验并按规则给职位评分，留有 Holds 记录
- 生成定制 CV 与求职信，附 .tex 源码与解析器回读检查
- 13 个斜杠命令覆盖从筛选到面试准备的完整流程
- 所有外发消息经用户批准，内置免费额度用量的自动停止点

## 适用场景

- 每天早晨自动筛选新职位并生成申请材料包
- 用 /ats-check 检查任意 CV 对任意职位的解析得分
- 准备面试问题与基于自己文件的答案练习
- 核查公司是否为英国持照 Skilled Worker 赞助商

## 场景标签

`工作流自动化` `AI 写作` · 领域:效率与自动化

## 证据(README 行号)

> L7:  An AI-powered job application framework built on Claude Code and n8n. Set up your profile, and let the agent evalua
> L55: Each step is a skill you can run in Claude Code as a slash command. `/run-now` also runs by itself every morning.
> L62: |`/build-packs`|Tailored CV, cover letter and counted form answers for each role on the day's list, checked and rea

## 星数曲线

```mermaid
xychart-beta
    title "sabdulmuiz/ai-job-search-agent 星数(近 3 点)"
    x-axis ["2026-12-12", "2026-12-14", "2026-12-17"]
    y-axis "stars" 2 --> 6
    line [3, 5, 5]
```

2026-12-12 3 → 2026-12-17 5（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-11 · 置信度 high · 依据 README sha `a85a08a2857a` · [字段定义](../../DATASET.md)*
