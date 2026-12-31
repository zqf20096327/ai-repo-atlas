# hanshangai/codeflow

⭐ 13 · TypeScript · Apache-2.0 · 推送 2026-12-30 · [GitHub](https://github.com/hanshangai/codeflow) · [官网](https://codeflowai.cn) · 组织维护 · 中文 README

**开发者可用的 AI 多智能体编码工作台，从需求推进到交付**

开源桌面工作台（Electron），以 Super Agent 作为总调度，协调产品经理、技术、评审、测试、交付五位专家 Agent，从需求澄清推进到可验收交付。核心机制包括：可视化协作画布设置专家、任务节点与人工确认点；集中维护规格（需求/约束/验收标准）；按任务切换 Codex 或 Claude 执行引擎并从可用渠道选模型；提供任务耗时、模型用量等协作度量。可自定义专家与协作模式。安装方式为下载桌面版或 Node.js/pnpm 源码启动；官方 Server 独立维护，不在开源仓库内。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- Super Agent 协调五位产研专家 Agent，从需求澄清推进到交付
- 可视化协作画布：自定义专家、任务节点与人工确认点
- 可视化规格管理：需求、约束与验收标准集中维护
- 可切换 Codex 或 Claude 执行引擎与模型渠道

## 适用场景

- 把需求描述给 Super Agent，自动完成实现、评审与测试
- 按团队研发方法定制专家协作流程
- 复盘任务的执行记录与模型用量

## 场景标签

`编码 Agent` `多智能体` · 领域:Agent 开发

## 证据(README 行号)

> L10: **开源的 AI Native 开发工作台**
> L12: 它的 Super Agent 是“总调度”，协调产品经理、技术专家、评审专家、测试专家、交付专员等专家 Agent，从需求澄清一路自主推进到可验收交付。你也可以自定义专家和协作模式，让 Super Agent 按团队的研发方法组织
> L30: Super Agent 按团队协作模式分派任务。专家使用项目规格、技能、MCP 和工具，通过 Codex 或 Claude 引擎执行。可选模型取决于所用引擎、渠道和配置。

## 星数曲线

```mermaid
xychart-beta
    title "hanshangai/codeflow 星数(近 2 点)"
    x-axis ["2026-12-30", "2026-12-31"]
    y-axis "stars" 12 --> 14
    line [13, 13]
```

2026-12-30 13 → 2026-12-31 13（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-30 · 置信度 mid · 依据 README sha `f19ef65608cf` · [字段定义](../../DATASET.md)*
