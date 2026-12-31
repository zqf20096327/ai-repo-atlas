# khang99kl/antigravity-pojia

⭐ 313 · Python · NOASSERTION · 推送 2026-12-28 · [GitHub](https://github.com/khang99kl/antigravity-pojia) · [官网](https://khang99kl.github.io/antigravity-pojia/) · 个人维护 · 中文 README

**面向 Antigravity 用户的提示词预设与规则/钩子配置包**

以工作流扩展层形式管理 Antigravity 编码工作区的配置：提供系统提示词预设、规则技能包与在关键 agent 动作前后触发的生命周期钩子，支持一键启用与一键还原，声明兼容 Antigravity 2.4x。README 自述仅做提示词与配置管理、默认本地运行无遥测；安装方式为 git clone 源码后以 Python 模块运行，MIT 许可。README 中含『最强』『自测通过率 100%』等表述，均标注为自测口径。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-knowledge` | 知识聚合/清单类 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 提供 system prompt / rules / hooks 三类配置预设
- 一键启用与一键还原（回滚）机制
- 声明兼容 Antigravity 2.4x，支持 Windows/macOS/CLI
- README 自述本地运行、无遥测，MIT 许可

## 适用场景

- 为 Antigravity 工作区批量配置提示词预设与规则
- 需要在修改 agent 配置后快速回滚的场景
- 按项目架构标准给 agent 动作挂接生命周期钩子

## 场景标签

`提示工程` · 领域:Agent 开发

## 证据(README 行号)

> L31: |Antigravity 破甲提示词预设（system prompt / rules / hooks）|默认开启|
> L25: Unlocking deeper operational control in Antigravity coding workspaces becomes practical when integrating antigravit
> L45: python -m antigravity_pojia

## 星数曲线

```mermaid
xychart-beta
    title "khang99kl/antigravity-pojia 星数(近 5 点)"
    x-axis ["2026-12-25", "2026-12-26", "2026-12-27", "2026-12-30", "2026-12-31"]
    y-axis "stars" 101 --> 332
    line [120, 219, 223, 313, 313]
```

2026-12-25 120 → 2026-12-31 313（+193）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-30 · 置信度 mid · 依据 README sha `f301f47dd570` · [字段定义](../../DATASET.md)*
