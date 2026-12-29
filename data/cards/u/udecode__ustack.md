# udecode/ustack

⭐ 1,169 · JavaScript · 推送 2026-12-27 · [GitHub](https://github.com/udecode/ustack) · 组织维护

**面向 agent 的共享技能库：审计、视频转写与 pstack 同步**

udecode 维护的共享 agent 技能集合，覆盖 pstack 插件未包含的能力：检查与测试审计（check-audit、test-pruning）、技能与覆写审计（skill-audit）、视频片段与转写、pstack 的安装与同步（sync-pstack）。通过 Skills CLI 按技能与目标 agent 安装，默认项目级作用域，支持 --global 用户级安装；提供 validate-skills 校验 frontmatter、结构与测试，build-workflow.mjs 重新生成 SKILLS.md 并解析依赖。上游技能不内嵌源码，按 upstream-skills.json 固定安装命令。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `none` | — |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 提供 check-audit、skill-audit 等审计类技能
- npx skills add 命令按技能与 agent 安装，支持项目级与全局作用域
- validate-skills 检查 frontmatter、结构预算并运行技能测试文件
- 上游技能以固定版本引用，不复制源码

## 适用场景

- 为多个 agent 统一安装同一套共享技能
- 对项目中的技能与覆写做审计
- 同步并统一各项目的 pstack 插件版本与覆写块

## 场景标签

`编码 Agent` `语音识别` · 领域:编码与开发

## 证据(README 行号)

> L3: Shared skills that the pstack plugin does not cover: check and test audits (`check-audit`, test-pruning core adapted
> L22: Install a skill with the Skills CLI, naming the skill and each agent, for example `npx skills add udecode/ustack --

## 星数曲线

```mermaid
xychart-beta
    title "udecode/ustack 星数(近 6 点)"
    x-axis ["2026-11-30", "2026-12-03", "2026-12-18", "2026-12-25", "2026-12-27", "2026-12-29"]
    y-axis "stars" 1164 --> 1170
    line [1165, 1166, 1167, 1168, 1169, 1169]
```

2026-11-30 1,165 → 2026-12-29 1,169（+4）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-03 · 置信度 mid · 依据 README sha `19e46575a0d8` · [字段定义](../../DATASET.md)*
