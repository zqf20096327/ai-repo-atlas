# umutyesildal/berlin-job-search

⭐ 77 · Python · MIT · 推送 2026-12-20 · [GitHub](https://github.com/umutyesildal/berlin-job-search) · [官网](https://github.com/umutyesildal/berlin-job-search) · 个人维护

**面向德国求职者的 AI 求职教练 skill：找职位、查德语/签证/薪资、写 CV、模拟面试**

以 agent skill 形式分发的求职工具，给使用 Claude Code、Codex、Cursor、Gemini CLI、OpenCode 或 ChatGPT 的用户提供德国求职流程支持：搜索 Bundesagentur、Arbeitnow、LinkedIn 等来源的职位，引用原文核查德语要求、Blue Card 薪资门槛与合同条款，生成德文 Lebenslauf 或英文 CV 并做 ATS 检查，提供模拟面试与应用追踪。数据本地存储于 job-search/ 目录，不代发申请，无需 API key。MIT 许可。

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

- 从德英双语职位来源搜索并按匹配度 1–5 打分，引用原文标出德语要求
- 按年度更新的 Blue Card 薪资门槛核查 offer 薪资，支持多类签证路线说明
- 生成德文 Lebenslauf/Anschreiben 或英文 CV，逐条对照原 CV 核查后渲染 PDF
- 标记招聘广告中的隐藏文本（如诱导 AI 评分的提示注入内容）

## 适用场景

- 我在柏林找招聘类职位，想筛掉需要流利德语的岗位
- 检查某个职位广告是否真的要求德语，并核对薪资是否达到 Blue Card 门槛
- 把英文 CV 转成符合德国习惯的 Lebenslauf 并做 ATS 检查
- 练习德语或英语模拟面试并追踪投递进展

## 场景标签

 · 领域:职业/求职工具

## 证据(README 行号)

> L5: **An AI job-search coach that knows how hiring works in Germany.** Berlin first, Germany-wide.
> L20: This skill gives your AI agent that knowledge, plus live job data and tools that do the
> L89: |**Check**|German requirement with the quoted line, gross pay against dated Blue Card thresholds when the offer ter

## 星数曲线

```mermaid
xychart-beta
    title "umutyesildal/berlin-job-search 星数(近 11 点)"
    x-axis ["2026-11-24", "2026-11-25", "2026-11-26", "2026-11-29", "2026-12-03", "2026-12-07", "2026-12-12", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23"]
    y-axis "stars" 63 --> 78
    line [64, 69, 70, 71, 72, 73, 74, 75, 76, 77, 77]
```

2026-11-24 64 → 2026-12-23 77（+13）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-21 · 置信度 high · 依据 README sha `7ad2ce682cb4` · [字段定义](../../DATASET.md)*
