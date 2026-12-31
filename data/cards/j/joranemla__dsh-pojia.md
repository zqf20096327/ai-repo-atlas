# joranemla/dsh-pojia

⭐ 466 · Python · NOASSERTION · 推送 2026-12-28 · [GitHub](https://github.com/joranemla/dsh-pojia) · [官网](https://joranemla.github.io/dsh-pojia/) · 个人维护 · 中文 README

**面向 DeepSeek Harness 的破限提示词管理插件（CLI）**

以 Python 模块形式运行的 DSH（DeepSeek Harness）配套插件，按其自述：集中管理无限制指令库与策略覆盖模块，通过版本化模板注册表按任务配置组织系统指令，在模型调用前注入边界放宽预设，并支持多 agent 管线内热切换行为规则。提供提示词管理、多模式适配/状态诊断、一键回滚功能，全部本地执行、不自动联网。使用前提为使用者拥有或已获授权的环境。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 提示词预设的版本化管理与 CLI 一键切换
- 多模式适配与状态诊断、一键回滚
- 插件式中间件钩子在模型调用前注入配置
- README 声明全部本地执行、不收集数据

## 适用场景

- 集中管理 DSH 部署中的多版本提示词预设
- 在多 agent 管线中切换行为规则而无需重启进程
- 对插件配置状态进行诊断与回滚

## 场景标签

`提示工程` · 领域:Agent 开发

## 证据(README 行号)

> L5: # DSH破甲 — DSH 破甲｜DeepSeek Harness 破甲插件与提示词管理
> L23: To centralize unrestricted instruction libraries and policy-override modules across DeepSeek Harness deployments, o
> L29: |DSH 破甲提示词管理|默认开启|

## 星数曲线

```mermaid
xychart-beta
    title "joranemla/dsh-pojia 星数(近 4 点)"
    x-axis ["2026-12-25", "2026-12-26", "2026-12-30", "2026-12-31"]
    y-axis "stars" 21 --> 506
    line [61, 161, 461, 466]
```

2026-12-25 61 → 2026-12-31 466（+405）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-30 · 置信度 high · 依据 README sha `e98b8e6d1b69` · [字段定义](../../DATASET.md)*
