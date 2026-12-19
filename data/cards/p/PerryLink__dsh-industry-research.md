# PerryLink/dsh-industry-research

⭐ 231 · TypeScript · Apache-2.0 · 推送 2026-12-19 · [GitHub](https://github.com/PerryLink/dsh-industry-research) · [官网](https://www.npmjs.com/package/dsh-industry-research) · 个人维护 · 中文 README

**DeepSeek Harness 的行业/公司研究领域包：产出带来源的可核查研究报告**

面向 DeepSeek Harness 宿主的社区插件（v0.3.38），把行业研究拆成可回放流水线：industry_map 建产业链结构图、industry_track 经 ctx.web 跟踪公开源政策/要闻、company_scan 生成公司速览卡、industry_report 汇总产出报告。每个带值指标必须带 sourceRef 与日期，缺口为显式槽位；产物落盘 versions.jsonl 账本并校验 SHA-256。只读公开源、不接交易、不预测价格、不构成投资建议；通过 dsh plugin 命令或 DSH Desktop 市场安装。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 四个工作区工具 + 两个中英双语方法论技能，经 skill 工具按需加载
- 带值指标强制 sourceRef/statusAsOf，交付前跑确定性契约校验，不通过即响亮失败
- 产物全量入 versions.jsonl 账本，读取时校验 SHA-256，不一致即失败
- 支持 ctx.web 快照抓取、RSS/Atom、来源主机白/黑名单与离线模式

## 适用场景

- 为某行业建立带来源与缺口声明的产业链结构图
- 跟踪公开源政策与行业要闻并保留版本化快照证据
- 从工作区数据文件批量生成公司研究速览卡
- 组装带证据回溯与正反方小节的行业研究报告

## 场景标签

`工作流自动化` `科研工具` · 领域:效率与自动化

## 证据(README 行号)

> L11: 面向 DeepSeek Harness 的行业/公司研究领域包：四个工作区工具 + 两个方法论技能，只读公开源，只做研究支持。
> L44: `dsh-industry-research` 把行业研究拆成一条可回放的流水线：先建产业链结构图，再跟踪公开源政策与要闻，然后扫描公司出速览卡，最后组装成可核查报告。每个带值的指标必须带 `sourceRef`，每个缺口是显式槽
> L95: - **`industry_report`** —— 汇总结构图、时间线与公司卡产出可核查报告。产出前跑确定性交付契约校验（区块、状态/价格断言、占位符残留；不通过即响亮失败，绝不交付半成品）。时间线条目按 `evidenceCa

## 星数曲线

```mermaid
xychart-beta
    title "PerryLink/dsh-industry-research 星数(近 8 点)"
    x-axis ["2026-11-20", "2026-11-22", "2026-11-25", "2026-12-03", "2026-12-07", "2026-12-12", "2026-12-16", "2026-12-19"]
    y-axis "stars" 224 --> 232
    line [225, 226, 227, 228, 229, 230, 231, 231]
```

2026-11-20 225 → 2026-12-19 231（+6）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 high · 依据 README sha `b5ce1e1bba7c` · [字段定义](../../DATASET.md)*
