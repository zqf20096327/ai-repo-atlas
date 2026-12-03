# SolvAI/open-hormozi

⭐ 3 · Python · MIT · 推送 2026-10-23 · [GitHub](https://github.com/SolvAI/open-hormozi) · 组织维护

**填写一张表单，本地生成完整商业获客策略文档包**

定位为 ACQ AI（Alex Hormozi 的商业顾问 AI）的开源替代项目，与 Hormozi 本人无关联。用户填写约 50 个问题的表单后，应用先用规则加 Claude Opus 推理诊断业务瓶颈并选择获客渠道，再按依赖顺序生成 18-31 份文档（报价、定价、漏斗、销售话术、路线图等），输出品牌化 PDF、Excel、图表与 HTML 页面的 ZIP 包。全部在本机运行，使用用户自己的 Anthropic API key，Web 界面监听 localhost，支持任务队列、取消与断点续跑。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 一次表单生成 18-31 份文档，按依赖顺序保持内容一致
- 规则加 Claude Opus 推理的诊断环节：识别瓶颈、阶段与匹配渠道
- 按业务模式触发不同文档组合，输出含封面与表格的品牌化 PDF
- 支持队列、取消、Resume 续跑及改答案重跑对比

## 适用场景

- 为本地小店或 B2B 咨询服务生成定价与获客方案
- 创业前用一晚生成完整的发布路线图与销售脚本
- 对比不同业务假设下的策略版本

## 场景标签

`AI 助手` `AI 写作` · 领域:对话与助手

## 证据(README 行号)

> L8:  The open-source alternative to ACQ AI, Alex Hormozi's AI business advisor.
> L90: 1. **Diagnostic.** Rules derived from the form plus a deep reasoning pass with Claude Opus find your
> L12:  and a week-by-week launch roadmap. It all runs on your computer with your own Anthropic key.

## 星数曲线

```mermaid
xychart-beta
    title "SolvAI/open-hormozi 星数(近 2 点)"
    x-axis ["2026-11-30", "2026-12-03"]
    y-axis "stars" 2 --> 4
    line [3, 3]
```

2026-11-30 3 → 2026-12-03 3（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-30 · 置信度 high · 依据 README sha `2617685d3706` · [字段定义](../../DATASET.md)*
