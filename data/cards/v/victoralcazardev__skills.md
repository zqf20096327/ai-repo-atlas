# victoralcazardev/skills

⭐ 17 · Shell · NOASSERTION · 推送 2026-12-22 · [GitHub](https://github.com/victoralcazardev/skills) · [官网](https://victoralcazar.com) · 个人维护

**给 AI 编码 agent 的跨 harness 证据优先技能包（14 个）**

一组以 SKILL.md 形式发布的 agent 技能，分为 5 个模块：并行代码库/网络侦察、Orchestrator v2 计划编写与审计、多模型评审面板（在 bwrap 沙箱内执行、盲评、路径:行号证据先行）、生产就绪审计与知识沉淀、Linux 会话收尾/检查点。技能逻辑与个人配置分离，配置存放于 ~/.config/skills/；按模型触发或用户显式调用分级控制上下文占用。支持 npx、Claude 插件市场、git 手动安装三种方式，Linux 专属功能标注为 experimental。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 14 个技能覆盖研究、规划、多模型评审、加固与会话生命周期
- 多模型评审面板在 bwrap 沙箱内隔离执行，bwrap 缺失即退出
- SKILL.md 与 agents/openai.yaml 触发策略同步校验（tests/check-skills.sh）
- 技能逻辑与个人配置分离，配置目录不存放密钥

## 适用场景

- 为 Claude Code/Codex 等 agent 工具批量安装结构化工作流技能
- 对高风险决策做多模型盲评并要求 path:line 证据
- 把计划交给较弱的本地执行器按微切片执行
- 离线运行验证套件校验技能元数据与隐私泄漏

## 场景标签

`编码 Agent` `代码审查` · 领域:编码与开发

## 证据(README 行号)

> L3: **Harness-agnostic, evidence-first workflows for AI coding agents.**
> L18: - **Works everywhere:** flat `skills/<name>/SKILL.md` layout + synced `agents/openai.yaml` policies for Claude Code

## 星数曲线

```mermaid
xychart-beta
    title "victoralcazardev/skills 星数(近 2 点)"
    x-axis ["2026-12-10", "2026-12-27"]
    y-axis "stars" 16 --> 18
    line [17, 17]
```

2026-12-10 17 → 2026-12-27 17（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 high · 依据 README sha `82b8639aadf3` · [字段定义](../../DATASET.md)*
