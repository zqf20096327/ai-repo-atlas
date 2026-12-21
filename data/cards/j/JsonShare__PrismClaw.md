# JsonShare/PrismClaw

⭐ 19 · Python · MIT · 推送 2026-12-19 · [GitHub](https://github.com/JsonShare/PrismClaw) · [官网](https://jsonshare.github.io/PrismClaw/) · 组织维护

**企业私有化部署的多用户多 Agent 平台，任务产出可交付文件**

面向企业内网的浏览器/服务器架构 Agent 平台：用户登录浏览器后以自然语言下达任务，Agent 规划、检索、调用技能与工具并生成文档，任务以可下载的文件收尾。内置医疗（参考实现）、法律（骨架）、办公、研究四类场景；提供多层记忆与空闲期整理、内核级沙箱、DLP、敏感操作审批与审计。支持 Docker 单机或源码部署，后端 FastAPI + Redis + PostgreSQL，需内网 OpenAI 兼容模型端点。医疗为完整实现，其他场景成熟度不同。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 任务以可下载文件交付，左侧展示执行轨迹、右侧实时预览产物
- 私有化部署：数据、密钥、审计全程留在内网，可指向内网 OpenAI 兼容端点
- 多层记忆加空闲期整理机制（L1-L4 + Dreaming）
- 敏感操作（外发、写入、批量变更）停在审批关口等人确认

## 适用场景

- 医院内在内网部署，医生起草病历与检索文献指南
- 法务场景做合同审查与合规检查的入口
- 办公场景生成会议纪要、文档处理与流程自动化
- 企业内多人多 Agent 并行推进任务且数据不出内网

## 场景标签

`Agent 框架` `多智能体` · 领域:Agent 开发

## 证据(README 行号)

> L30: So PrismClaw inverts all three: the whole stack runs on your own machines, staff open a browser and start working, 
> L46: 2. **The agent plans.** It plans, retrieves, calls skills and tools, reads files, writes code and generates documen
> L74: |**Private deployment**|The whole stack runs on your machines; data never reaches a third party. Models can point a

## 星数曲线

```mermaid
xychart-beta
    title "JsonShare/PrismClaw 星数(近 4 点)"
    x-axis ["2026-12-10", "2026-12-19", "2026-12-20", "2026-12-21"]
    y-axis "stars" 2 --> 20
    line [3, 4, 13, 19]
```

2026-12-10 3 → 2026-12-21 19（+16）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-10 · 置信度 high · 依据 README sha `408fc731d8a4` · [字段定义](../../DATASET.md)*
