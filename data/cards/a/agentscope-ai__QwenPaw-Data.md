# agentscope-ai/QwenPaw-Data

⭐ 221 · Python · Apache-2.0 · 推送 2026-12-13 · [GitHub](https://github.com/agentscope-ai/QwenPaw-Data) · 组织维护 · 中文 README

**面向企业数据分析的 agentic 数据系统：问题到可溯源报告**

围绕数据集为分析单元、语义落地、人机共同演进三原则构建的企业数据分析系统。由五个组件协作：DataBridge 以本体/知识图谱/元数据图/用户图治理企业语义与数据映射；Skill-Hub 存放可复用分析方法（路由、工作流、异常检测、归因等技能）；Host 将技能物化为 DAG 执行图并调度工具（SQL、Python、文件、报告）；Self-Judge 在独立上下文复核需求、过程与证据；RSI 将任务记录与反馈转为经验证的修订。提供浏览器 Console、CLI、Headless HTTP 服务等接入方式，本地安装无需登录与账号。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- DataBridge 知识图谱+元数据图将业务术语映射到物理表与字段
- Host 将技能物化为 DAG 执行图，支持并行调度与工件溯源记录
- Self-Judge 独立上下文复核，RSI 候选修订先验证后生效、带回滚路径
- 独立浏览器 Console 免安装免账号，另提供 CLI 与 HTTP+SSE Headless 服务

## 适用场景

- 监控 DAU、营收等核心指标并定位异常波动的区域或渠道
- 让分析师通过对话完成取数、下钻、归因到出报告的完整分析
- 将月度/季度周期性业务报告流程自动化
- 平台团队通过 DataBridge UI 管理语义配置与图谱资产

## 场景标签

`数据分析` `知识图谱` · 领域:效率与自动化

## 证据(README 行号)

> L11: **QwenPaw-Data is an agentic data system built for enterprise data analysis.**
> L17: QwenPaw-Data 2.0 is organized around three design principles: the **data-native** principle treats the dataset as t
> L102: QwenPaw-Data is designed for serious analytical work that data teams handle day to day, including:

## 星数曲线

```mermaid
xychart-beta
    title "agentscope-ai/QwenPaw-Data 星数(近 17 点)"
    x-axis ["2026-11-15", "2026-11-16", "2026-11-18", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-26", "2026-11-28", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-09", "2026-12-10", "2026-12-13", "2026-12-14"]
    y-axis "stars" 195 --> 223
    line [197, 198, 201, 202, 204, 205, 206, 207, 208, 210, 211, 212, 213, 215, 219, 221, 221]
```

2026-11-15 197 → 2026-12-14 221（+24）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-13 · 置信度 high · 依据 README sha `582da6c51885` · [字段定义](../../DATASET.md)*
