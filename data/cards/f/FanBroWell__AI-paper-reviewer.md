# FanBroWell/AI-paper-reviewer

⭐ 53 · Python · MIT · 推送 2026-12-31 · [GitHub](https://github.com/FanBroWell/AI-paper-reviewer) · 个人维护 · 中文 README

**面向顶会投稿者的论文自审 prompt 工具箱**

一组可直接复制到 AI 对话工具（Claude/ChatGPT/Gemini/Codex）的论文审查 prompt 文件，按工作流组织为核心审稿、章节专项、双盲检查、rebuttal 起草等 15 个入口。综合多届顶会 reviewer guidelines 与 OpenReview 公开讨论整理出 10 维度审查框架和 4 级红旗体系。无需安装配置，用户粘贴 prompt 与去标识化的论文段落即可获得分级问题与改写建议。README 明确声明它不是独立自动审稿软件，不保证发现所有问题或录用。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-knowledge` | 知识聚合/清单类 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 10 维度审查框架：逻辑/实证/写作/引用/符号/双盲/格式/语言/结构/红旗
- 4 级红旗体系（Critical/Major/Minor/Pass）标注修复优先级
- 15 个分场景 prompt 文件，覆盖整篇审查到 rebuttal 起草
- 中英双版本 README 与对应 prompts

## 适用场景

- 投稿 NeurIPS/ICML/ICLR 等顶会前自查 claim 与实验表述
- 检查正文和 metadata 里的双盲匿名泄露
- 起草 rebuttal 回应审稿意见

## 场景标签

`提示工程` `科研工具` · 领域:Agent 开发

## 证据(README 行号)

> L7: 面向 NeurIPS、ICML、ICLR、AAAI、KDD 等顶会投稿场景的严格论文自审 prompt 工具箱。它帮助你在投稿前检查逻辑、claim、实验、引用、双盲匿名、可复现性和 rebuttal 风险。
> L29: AI-paper-reviewer 是一组可直接复制到 Claude / ChatGPT / Gemini / Codex 的 paper review prompts。它综合 **NeurIPS / ICML / ICLR / 

## 星数曲线

```mermaid
xychart-beta
    title "FanBroWell/AI-paper-reviewer 星数(近 4 点)"
    x-axis ["2026-12-03", "2026-12-06", "2026-12-19", "2027-01-01"]
    y-axis "stars" 50 --> 54
    line [51, 52, 53, 53]
```

2026-12-03 51 → 2027-01-01 53（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-01 · 置信度 high · 依据 README sha `890784468595` · [字段定义](../../DATASET.md)*
