# ashley-sarahsep/job-alert-scorer

⭐ 10 · Python · MIT · 推送 2026-06-24 · [GitHub](https://github.com/ashley-sarahsep/job-alert-scorer) · [官网](https://ashley-sarahsep.github.io/job-alert-scorer/) · 个人维护

**读取 Gmail 求职邮件，用 AI 打分并通过邮件返回排序摘要**

一个 Python 编写的求职邮件分诊工具：从 Gmail 读取 LinkedIn/Indeed 等求职提醒邮件，抓取完整职位描述，按用户的候选人画像文件用 AI 模型对每个职位 1-10 打分（含匹配点、差距、硬性排除项、Apply/Consider/Pass 建议），输出排序邮件及 CSV/markdown 文件。标题预过滤器在产生打分成本前排除明显不符职位；打分按职位 ID 缓存，Anthropic 提示词走缓存计费。需要 Python 3.10+、Gmail 账号、Anthropic API key 与候选人画像文件，首次配置约 30 分钟。另提供无需安装的 Claude/ChatGPT 无代码替代用法。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 从 Gmail 读取 LinkedIn/Indeed 提醒，支持 generic 解析器扩展其他招聘板
- 标题关键词预过滤 skip/keep 列表，打分前排除明显不符职位
- 职位描述经 Greenhouse/Lever/Ashby 公开 API 抓取，可选 AI 网页搜索回退
- 按职位 ID 缓存打分结果，重复职位不重复计费

## 适用场景

- 每天自动读取订阅的职位提醒邮件并收到按匹配度排序的摘要
- 非技术行业求职者按自己的画像给职位打分筛选
- 控制求职筛选成本：只对通过预过滤的新职位付费打分

## 场景标签

`工作流自动化` `AI 助手` · 领域:效率与自动化

## 证据(README 行号)

> L3: Read job-alert emails from Gmail, fetch the full job descriptions, score each
> L39:  Apply/Consider/Pass recommendation - via your choice of AI provider.
> L196: This release uses **Anthropic (Claude)**. Set the model in `config.yaml` and put

## 星数曲线

```mermaid
xychart-beta
    title "ashley-sarahsep/job-alert-scorer 星数(近 2 点)"
    x-axis ["2026-12-26", "2026-12-30"]
    y-axis "stars" 9 --> 11
    line [10, 10]
```

2026-12-26 10 → 2026-12-30 10（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 high · 依据 README sha `34d1ca121cc2` · [字段定义](../../DATASET.md)*
