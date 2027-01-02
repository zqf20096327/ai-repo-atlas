# cabbage2000-lab/data-analysis-skills

⭐ 31 · HTML · MIT · 推送 2026-12-30 · [GitHub](https://github.com/cabbage2000-lab/data-analysis-skills) · 个人维护 · 中文 README

**让 Claude Code 等 agent 将数据文件生成 HTML 分析报告的技能**

一个 SKILL.md 格式的数据分析技能，可安装在 Claude Code、Codex CLI、WorkBuddy 三个宿主中；用户提供 CSV/Excel/JSON/TSV 后按五阶段流程（数据理解→清洗→指标计算→分析→报告生成）输出单文件交互式 HTML 报告，含 13 个行业模板与按需加载的统计方法模块；也支持直接回答统计问题。安装方式有对话粘贴、插件市场一条命令、git clone 加同步脚本三条路径。限制：各宿主技能目录互不读取需分别安装；交互图表加载依赖 CDN 网络。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 13 个行业专项模板（零售、SaaS、制造、医疗运营等）按业务问题自动选择
- 输出单文件交互式 HTML 报告，六段结构、结论前置、每图配解读
- 多数据集输入先枚举来源并确认关联策略，处理决策记录于附录
- 统计纪律：不引用虚构行业基准、相关不推断因果

## 适用场景

- 把订单/销售数据交给 agent 生成带图表解读的业务分析报告
- 快速获得 A/B 测试的 p 值、置信区间等统计结论
- 为预算执行、基金、库存等数据做行业视角的经营复盘

## 场景标签

`数据分析` · 领域:效率与自动化

## 证据(README 行号)

> L9: Use this **Agent Skill** in Claude Code, Codex CLI, or WorkBuddy. Share a CSV, Excel, JSON, or TSV file to get a **s
> L21: |**Claude Code**|`~/.claude/skills/data-analysis-skills`|T1–T14 ran against the earlier English instructions. A ful
> L166: When the task calls for specialized methods — A/B testing, time-series forecasting, causal inference, machine lear

## 星数曲线

```mermaid
xychart-beta
    title "cabbage2000-lab/data-analysis-skills 星数(近 3 点)"
    x-axis ["2026-12-03", "2026-12-31", "2027-01-02"]
    y-axis "stars" 28 --> 32
    line [29, 31, 31]
```

2026-12-03 29 → 2027-01-02 31（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-02 · 置信度 high · 依据 README sha `2dfc8de7faa6` · [字段定义](../../DATASET.md)*
