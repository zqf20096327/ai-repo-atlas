# NeuroSkill-com/skills

⭐ 14 · NOASSERTION · 推送 2026-12-24 · [GitHub](https://github.com/NeuroSkill-com/skills) · [官网](https://neuroskill.com) · 组织维护

**为 NeuroLoop 生物识别 AI 伴侣提供的 EXG 技能 markdown 集合**

NeuroSkill-com 发布的 npm 技能包，收录面向 NeuroLoop™ 生物识别 AI 伴侣的 markdown 技能文件。技能按 EXG 数据与 API、LLM、协议干预等类别组织，覆盖状态查询、会话检索、睡眠分期、标注、截图跨模态搜索、设备端 LLM 推理服务器及专注/压力/睡眠等干预协议。运行机制：harness 在每条用户消息上注入实时 EXG 快照，按领域信号加载对应 SKILL.md，并向 agent 暴露 8 个工具。需配合 Muse 或 OpenBCI 实时 EXG 设备使用。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-knowledge` | 知识聚合/清单类 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 约 30 个技能文件按 EXG 数据、LLM、协议干预三类组织
- 上下文加载机制：按用户消息领域信号注入对应 SKILL.md
- 向 agent 提供 8 个工具（命令执行、标注、协议执行、记忆读写、网页搜索）
- 内置 OpenAI 兼容 API 的设备端 LLM 推理服务器技能

## 适用场景

- 为我的 Muse/OpenBCI 设备的 NeuroLoop 配置 EXG 查询与标注技能
- 让 agent 依据脑电状态执行专注、压力、睡眠干预协议
- 通过技能文件扩展 agent 对睡眠、会话历史数据的分析能力

## 场景标签

`Agent 框架` `提示工程` · 领域:Agent 开发

## 证据(README 行号)

> L8: A collection of NeuroSkill EXG skills for NeuroLoop™️ — a biometric AI companion powered by a real-time EXG device (
> L10: ## Skills

## 星数曲线

```mermaid
xychart-beta
    title "NeuroSkill-com/skills 星数(近 2 点)"
    x-axis ["2026-12-04", "2027-01-02"]
    y-axis "stars" 13 --> 15
    line [14, 14]
```

2026-12-04 14 → 2027-01-02 14（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-29 · 置信度 mid · 依据 README sha `299f4703eeeb` · [字段定义](../../DATASET.md)*
