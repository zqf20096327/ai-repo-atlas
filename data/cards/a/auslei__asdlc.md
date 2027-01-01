# auslei/asdlc

⭐ 3 · JavaScript · MIT · 推送 2026-12-24 · [GitHub](https://github.com/auslei/asdlc) · [官网](https://anthonysun.ai/how-i-build) · 个人维护

**面向 Claude Code 用户的提示词安装式敏捷 SDLC 工作流配置**

asdlc 是一套以小模块组织的 Claude Code 配置：用户克隆仓库后让 Claude Code 将规则、子代理、斜杠命令与技能安装到单个项目或全局。工作流为计划优先的开发流程——按 Fix/Feature/Epic 分级，先头脑风暴与技术选型，验收标准转化为先行的失败测试，再构建、内/外测试循环、代码审查后合并。所有过程以纯文本记录在仓库 docs/ 目录并随代码版本化；文件繁重的工作委托给 test-runner 与 section-implementer 两个子代理执行。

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

- 计划优先工作流：验收标准在编码前转为失败测试，防止构建偏离
- 两个子代理（test-runner、section-implementer）分担上下文消耗
- 过程记录以纯文件形式与代码同库版本化，可从想法追踪到发布
- /plugin-diet 按上下文成本列出并按名停用未用插件

## 适用场景

- 在 Claude Code 中为每个功能建立先规划、先写测试的开发流程
- 让 Epic 在无人值守时按既定计划连续完成多个功能
- 把需求、技术选型与决策记录沉淀在仓库文档中供后续会话续接

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L1: # asdlc — an agentic SDLC config for Claude Code, installed by prompt
> L111: |`rule`|Always-on markdown instructions (the workflow, simplicity ladder, docs layout, model choices)|the scope's 
> L112: |`agent`|Claude Code sub-agents (`test-runner`, `section-implementer`)|`.claude/agents/`|

## 星数曲线

```mermaid
xychart-beta
    title "auslei/asdlc 星数(近 2 点)"
    x-axis ["2026-12-28", "2027-01-01"]
    y-axis "stars" 2 --> 4
    line [3, 3]
```

2026-12-28 3 → 2027-01-01 3（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 high · 依据 README sha `2569d60dabb0` · [字段定义](../../DATASET.md)*
