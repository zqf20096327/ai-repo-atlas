# retpara645/muse-paradox

⭐ 11 · Python · MIT · 推送 2026-12-10 · [GitHub](https://github.com/retpara645/muse-paradox) · [官网](https://muse.ai) · 个人维护 · 中文 README

**为 Muse AI agent 提供 333 个即装即用技能与 72 个专家 agent 的技能包**

面向 Meta 个人 AI agent Muse 的技能与 agent 定义集合：包含 333 个 Muse 自定义技能文件夹（SKILL.md + skill.yaml，均以 paradox_ 前缀命名）与 72 个可用作 subagent 的专家 agent 定义，覆盖视频制作、YouTube 切片、代码库知识图谱、编码规范与内容工作流。安装方式为下载仓库 zip 后由 Muse 复制到 workspace 目录；除一个 stdlib Python 脚本外均为文本文件，无构建步骤与依赖。大部分技能源自 ECC 项目（MIT）并保留原署名。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-knowledge` | 知识聚合/清单类 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 333 个 Muse 格式技能（14 个内置 prompt，319 个按任务描述自动匹配）
- 72 个专家 agent 定义，经 paradox_agent_router 以 subagent 方式运行（其中 44 个只读）
- 覆盖短视频制作 SOP、YouTube 病毒式片段剪辑、代码库记忆图谱与 10 条编码守则
- 无构建步骤、无依赖，zip 下载即装

## 适用场景

- 为 Muse agent 扩充视频制作与内容创作工作流
- 在 Muse 中对 YouTube 视频自动定位高热度时刻并切 9:16 片段
- 为代码库建立可查询的知识图谱并执行编码守则

## 场景标签

`代码审查` `知识图谱` `视频生成` · 领域:编码与开发

## 证据(README 行号)

> L3: 333 custom skills + 72 specialist agents for Muse (Meta's personal
> L9: - `custom-skills/` — 333 skill folders in Muse's own custom-skill format
> L14: - `agents-library/` — 72 specialist agent definitions (reviewers, architects,

## 星数曲线

```mermaid
xychart-beta
    title "retpara645/muse-paradox 星数(近 7 点)"
    x-axis ["2026-12-12", "2026-12-14", "2026-12-19", "2026-12-23", "2026-12-28", "2026-12-30", "2026-12-31"]
    y-axis "stars" 4 --> 12
    line [5, 6, 7, 8, 9, 11, 11]
```

2026-12-12 5 → 2026-12-31 11（+6）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-11 · 置信度 high · 依据 README sha `46028eb5fc78` · [字段定义](../../DATASET.md)*
