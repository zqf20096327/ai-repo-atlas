# Anbu-00001/CivicMesh

⭐ 25 · Jac · MIT · 推送 2026-11-26 · [GitHub](https://github.com/Anbu-00001/CivicMesh) · [官网](https://huggingface.co/spaces/Anbu-00001/CivicMesh) · 个人维护

**为危机人群匹配住房、食品、医疗、法律援助资格的图规则引擎**

用 Jac 图上运行的确定性规则引擎，将用户任意语言的一条消息转换为可解释的行动计划：对 76 个项目按 2026 年联邦政策表计算资格评分（硬性门槛 × 加权软条件），给出最小改进建议、一个信息价值最高的追问和按 Smith 规则排序的申请步骤。LLM 仅在答案显示后进行摘要与翻译；消息目录使 51 种语言首发响应无需模型。含危机升级层、快速退出、隐私会话与 axe-core 无障碍测试。作者自述为工作原型，独立盲审评分 4.5/10（非监督危机使用）。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 对 76 个项目毫秒级闭式计算资格评分，每条判据引用来源
- 数学先行、LLM 后置：模型仅在答案上屏后做摘要与翻译
- 支持 51 种语言首发响应（消息目录），NVIDIA Riva/Gemma 补充翻译
- 危机标志不可被否定取消，含仅升级第二层与快速退出

## 适用场景

- 查询自己符合哪些住房/食品/医疗/法律援助项目
- 以母语获得带电话号码与理由的申请步骤计划
- 为移民家庭提供多语言的项目资格初筛

## 场景标签

 · 领域:社会公益/公共服务

## 证据(README 行号)

> L11: ### A rules engine on a graph that routes people in crisis to the housing, food, healthcare, legal, cash and child 
> L37: **Math first, LLM last.** Every decision a caseworker would have to defend — who qualifies, why, what to do first —
> L82: - **Blue** is the deterministic critical path: the answer is computed, written in the user's language from the mess

## 星数曲线

```mermaid
xychart-beta
    title "Anbu-00001/CivicMesh 星数(近 4 点)"
    x-axis ["2026-11-20", "2026-11-21", "2026-12-05", "2026-12-19"]
    y-axis "stars" 24 --> 28
    line [27, 26, 25, 25]
```

2026-11-20 27 → 2026-12-19 25（-2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 mid · 依据 README sha `75b2c488e39f` · [字段定义](../../DATASET.md)*
