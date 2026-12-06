# brake71/1c-ssl-skills

⭐ 91 · Python · MIT · 推送 2026-12-03 · [GitHub](https://github.com/brake71/1c-ssl-skills) · 个人维护

**面向 1C:БСП 应用开发的 AI agent 技能包，提供真实模块与方法参考**

一个供 AI agent 使用的伞形技能（skill），帮助在 1C:БСП 3.1.11 应用开发中选择真实的公共模块与方法、考虑执行上下文、区分稳定 API 与内部 API。组成包括 SKILL.md 路由器、24 个主题参考手册，以及一个基于配置 XML 导出校验方法/区域的 Python 脚本。通过 curl/PowerShell 安装脚本部署到 Claude Code、Codex、OpenCode 等 agent 的技能目录，也支持从 Release 压缩包或 git clone 手动复制。面向使用 AI agent 进行 1C 平台开发的开发者。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-knowledge` | 知识聚合/清单类 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- SKILL.md 路由器 + 24 个主题参考手册（含场景、签名、示例与反模式）
- bsp_api.py 脚本按配置 XML 导出校验方法、区域与行号范围
- 安装脚本支持 Claude Code/Codex/OpenCode 及自定义目录，原子替换仅 bsp 目录
- 自带 RED/GREEN 行为评测框架（evals 语料库、reference 矩阵、fingerprint）

## 适用场景

- 让 AI agent 按 БСП 标准子系统规范编写 1C 代码
- 校验 agent 回答中的 БСП 方法签名是否存在于本地配置导出
- 为 1C 开发团队的 AI 编码助手补充领域知识库

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L3: Скил для AI-агента, который помогает применять 1С:БСП 3.1.11 в прикладной
> L102: - `references/` — 24 тематических справочника со сценариями, сигнатурами,
> L109: связанные разделы. Скил рассчитан на

## 星数曲线

```mermaid
xychart-beta
    title "brake71/1c-ssl-skills 星数(近 8 点)"
    x-axis ["2026-11-06", "2026-11-08", "2026-11-10", "2026-11-21", "2026-11-22", "2026-11-23", "2026-12-03", "2026-12-06"]
    y-axis "stars" 81 --> 92
    line [82, 85, 87, 88, 89, 90, 91, 91]
```

2026-11-06 82 → 2026-12-06 91（+9）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-28 · 置信度 high · 依据 README sha `cc07b1eccb0f` · [字段定义](../../DATASET.md)*
