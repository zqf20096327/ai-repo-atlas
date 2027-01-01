# jinleiphys/FUSION

⭐ 31 · Shell · NOASSERTION · 推送 2026-12-10 · [GitHub](https://github.com/jinleiphys/FUSION) · [官网](https://vibeinscience.com/) · 个人维护 · 中文 README

**核物理科研 AI agent 技能集：装跑验证开源代码+离线文献库**

以 agent 插件/技能形式分发的核物理研究工具集：24 个技能各驱动一款核物理开源代码（FRESCO、TALYS、SMASH、Geant4 等），教 agent 从上游源码安装、正确编写输入、运行、解析输出并按容差对照基准验证结果；另含贝叶斯 UQ、EXFOR 实验数据检索、INSPIRE/arXiv 引文核验等技能，以及 63,165 页离线 nucl-th 文献库（首次使用下载约 250 MB，用 grep 检索，无需 API key）。面向核物理研究者，安装到已有编码 agent 中使用。冷启动安装脚本覆盖情况已明示，仍属未充分测试。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 32 个技能驱动 24+ 款核物理开源代码的安装、输入编写、运行与输出解析
- 每个技能附基准验证说明（Tier 1 复现官方参考值、Tier 2 跨平台/物理不变量校验）
- 63,165 页 arXiv nucl-th 离线文献库，一次下载后离线 grep 检索
- 同一仓库适配 Claude Code、Codex、Antigravity、opencode 及通用 SKILL.md agent

## 适用场景

- 让 agent 代为完成 FRESCO/CCFULL 等反应计算的建模与运行
- 离线检索 nucl-th 文献并核验引文真实性
- 安装并验证实验室内难以搭建的核物理代码
- 用 EXFOR 实验数据对比理论计算结果

## 场景标签

`科研工具` · 领域:学习与行业

## 证据(README 行号)

> L56: An agent that already knows how to drive the open-source codes nuclear
> L71: FUSION ships one expert skill per code. Each teaches an agent to install that
> L218: The skills are the project; the agent is your choice. The same repository

## 星数曲线

```mermaid
xychart-beta
    title "jinleiphys/FUSION 星数(近 7 点)"
    x-axis ["2026-12-03", "2026-12-05", "2026-12-15", "2026-12-18", "2026-12-27", "2026-12-30", "2027-01-01"]
    y-axis "stars" 25 --> 32
    line [26, 27, 28, 29, 30, 31, 31]
```

2026-12-03 26 → 2027-01-01 31（+5）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `c08832d99a45` · [字段定义](../../DATASET.md)*
