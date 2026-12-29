# joranemla/dsh-pojia

⭐ 161 · Python · NOASSERTION · 推送 2026-12-27 · [GitHub](https://github.com/joranemla/dsh-pojia) · [官网](https://joranemla.github.io/dsh-pojia/) · 个人维护 · 中文 README

**DeepSeek Harness 的破限提示词管理与预设插件**

面向 DeepSeek Harness 部署的 CLI 插件，通过版本化模板注册表按任务档案组织系统指令预设，在模型调用前经可插拔中间件钩子注入预设配置，支持多 agent 管线中热切换行为规则而无需重启进程。功能包含提示词预设管理、多模式适配与状态诊断、一键回滚，全部本地执行不联网。通过 git clone 获取源码后以 Python 模块运行。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `None` |  |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 版本化预设注册表，含 6 个预设、支持 3 个平台
- 中间件钩子在模型调用前注入行为配置
- CLI 一键切换预设与一键回滚
- 全部本地执行，README 声明不自动联网、不收集数据

## 适用场景

- 在 DeepSeek Harness 多 agent 管线中切换行为规则预设
- 诊断插件状态并回滚残留配置

## 场景标签

`提示工程` · 领域:Agent 开发

## 证据(README 行号)

> L5: # DSH 破甲｜DeepSeek Harness 破甲插件与提示词管理
> L23: To centralize unrestricted instruction libraries and policy-override modules across DeepSeek Harness deployments, o

## 星数曲线

```mermaid
xychart-beta
    title "joranemla/dsh-pojia 星数(近 3 点)"
    x-axis ["2026-12-25", "2026-12-26", "2026-12-29"]
    y-axis "stars" 51 --> 171
    line [61, 161, 161]
```

2026-12-25 61 → 2026-12-29 161（+100）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-28 · 置信度 mid · 依据 README sha `60b3710459e2` · [字段定义](../../DATASET.md)*
