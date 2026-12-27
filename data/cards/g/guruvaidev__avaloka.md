# guruvaidev/avaloka

⭐ 153 · Python · Apache-2.0 · 推送 2026-12-25 · [GitHub](https://github.com/guruvaidev/avaloka) · [官网](https://www.avaloka.ai) · 组织维护

**数据分析 agent 团队：提问即得带代码与证据的分析报告**

Avaloka 是开源（Apache 2.0）的数据科学 agent 平台：用户对数据提问，多个 agent 规划分析、生成并检查 Python 代码、运行后返回答案及可复现的报告与 notebook。支持 CLI（无 API key）与 Docker Web 应用，可部署到 Kubernetes。内置 10 种分析配方、数据集目录与版本谱系、agent 执行轨迹审计、失败自动修复，以及多副本协同的 swarm 模式。数字均由实际运行的代码计算，另设验证器拦截模型编造的数值。商业版按 swarm 副本数与云连接器分级。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 10 种分析配方，报告以 HTML/Markdown 下载并附复现 notebook
- agent trace 可审计每次决策、执行与花费（页面及 GET /threads/{id}/trace）
- 模型生成代码在无密钥、无外网的隔离 executor 中运行
- 112 个分析技能库（93 个 ready），每个技能带统计守卫与已知答案的测试

## 适用场景

- 上传 CSV/Excel 提问，获得可审计的分析报告与代码
- 在内网用本地模型（granite4:3b）分析数据，不出环境
- 用 avaloka train 训练模型并用 avaloka chat 对话
- 用 swarm 把一个数据集拆分给多副本并行分析后合并答案

## 场景标签

`多智能体` `数据分析` · 领域:Agent 开发

## 证据(README 行号)

> L10: **Ask a question about your data. A team of AI agents plans the analysis,
> L14: Avaloka 2.0 is open source (Apache 2.0). Run it from the command line on your

## 星数曲线

```mermaid
xychart-beta
    title "guruvaidev/avaloka 星数(近 11 点)"
    x-axis ["2026-11-28", "2026-11-29", "2026-12-02", "2026-12-05", "2026-12-10", "2026-12-12", "2026-12-18", "2026-12-19", "2026-12-21", "2026-12-22", "2026-12-27"]
    y-axis "stars" 148 --> 158
    line [149, 150, 149, 150, 156, 157, 156, 155, 154, 153, 153]
```

2026-11-28 149 → 2026-12-27 153（+4）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 high · 依据 README sha `0ca9ec6e9d0d` · [字段定义](../../DATASET.md)*
