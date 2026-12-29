# guy915/open-coscientist

⭐ 19 · Python · Apache-2.0 · 推送 2026-12-26 · [GitHub](https://github.com/guy915/open-coscientist) · [官网](https://open-coscientist.com) · 个人维护

**把研究目标转化为带文献依据排序假设的多智能体科研工具**

开源复现 Google AI co-scientist 智能体设计的科研工具：用户输入研究目标后，supervisor 协调生成、反思、排序、进化、邻近与元评审六个智能体，执行文献检索、假设生成与事实核查、Elo 辩论锦标赛与进化，最终输出含排序假设、机制解释、建议实验与逐条出处的报告。运行中断后可从断点恢复，支持运行中插入约束与提问。托管服务默认走 OpenRouter 免费模型路由，每次浏览器每天默认 11 个免费额度；单进程 API + SQLite，定位为假设起点而非结论。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `None` |  |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- supervisor 协调六个智能体的多智能体架构，配确定性策略控制预算与收敛
- 假设以 [C*] 键引用检索来源，标记撤稿论文并对最终报告逐条核查支持/矛盾
- 内置 MCP 服务器接入 PubMed、OpenAlex、arXiv、UniProt、ChEMBL 等文献与数据库工具
- 运行中可添加约束、就证据提问并附加自有文档

## 适用场景

- 为药物重定位或机制问题生成带文献依据的竞争性假设
- 在运行中追加约束并追问证据来源，逐步收窄研究方向
- 为难以解释的实验观察检索文献并形成可检验的实验建议

## 场景标签

`多智能体` `科研工具` · 领域:Agent 开发

## 证据(README 行号)

> L3:  An open multi-agent research partner that turns a research goal into ranked, literature-grounded hypotheses.
> L15: question or an unexplained observation. Open Co-Scientist searches the
> L54: |**Bring your own key**|Use your preferred provider and larger run sizes; keys are encrypted at rest.|

## 星数曲线

```mermaid
xychart-beta
    title "guy915/open-coscientist 星数(近 5 点)"
    x-axis ["2026-12-07", "2026-12-10", "2026-12-20", "2026-12-26", "2026-12-29"]
    y-axis "stars" 15 --> 20
    line [16, 17, 18, 19, 19]
```

2026-12-07 16 → 2026-12-29 19（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-07 · 置信度 high · 依据 README sha `7026f590463f` · [字段定义](../../DATASET.md)*
