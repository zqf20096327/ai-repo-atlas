# umutyesildal/berlin-job-search

⭐ 71 · Python · MIT · 推送 2026-11-28 · [GitHub](https://github.com/umutyesildal/berlin-job-search) · [官网](https://github.com/umutyesildal/berlin-job-search) · 个人维护

**面向德国求职者的 AI Agent 求职教练技能**

一个可装入 Claude Code、Codex、Cursor、Gemini CLI 等 Agent 的求职技能（skill）：为 AI 提供德国求职领域知识（德语要求识别、Blue Card 薪资门槛、Lebenslauf 与英文 CV 差异），并通过脚本与公共 API 实时检索职位（Bundesagentur、Arbeitnow、LinkedIn 访客搜索、公司招聘板）、生成德/英文求职信、模拟面试打分、记录申请进度。本地运行、无需 API key，个人数据留在本机；法律与签证信息仅作参考。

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

- 六阶段流程：Find/Check/Apply/Interview/Track/Plan，结果存为 Markdown
- 检查职位德语要求、Blue Card 薪资门槛、Zeitarbeit 标记与隐藏文本注入
- 生成德文 Lebenslauf/Anschreiben 或英文 CV 并做 ATS 检查
- 覆盖各行业职位源（Bundesagentur、StepStone、XING、Greenhouse 等）

## 适用场景

- 在柏林/德国寻找英语友好的职位并筛选德语要求
- 用 AI 生成德文求职信并逐条核对简历真实性
- 用 Blue Card 薪资门槛评估 offer 是否够签证要求
- 模拟德语或英语面试并获得打分反馈

## 场景标签

`AI 助手` `AI 写作` · 领域:对话与助手

## 证据(README 行号)

> L5: **An AI job-search coach that knows how hiring works in Germany.** Berlin first, Germany-wide.
> L20: This skill gives your AI agent that knowledge, plus live job data and tools that do the
> L88: |**Find**|Live search with German and English titles, sources chosen for your field, off-target titles dropped, mem

## 星数曲线

```mermaid
xychart-beta
    title "umutyesildal/berlin-job-search 星数(近 22 点)"
    x-axis ["2026-10-26", "2026-10-27", "2026-10-28", "2026-10-29", "2026-10-30", "2026-10-31", "2026-11-01", "2026-11-02", "2026-11-08", "2026-11-10", "2026-11-11", "2026-11-13", "2026-11-15", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-29", "2026-11-30"]
    y-axis "stars" 0 --> 77
    line [5, 9, 12, 13, 14, 15, 19, 23, 45, 51, 55, 56, 57, 58, 59, 60, 61, 64, 69, 70, 71, 71]
```

2026-10-26 5 → 2026-11-30 71（+66）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-29 · 置信度 high · 依据 README sha `a44dea728579` · [字段定义](../../DATASET.md)*
