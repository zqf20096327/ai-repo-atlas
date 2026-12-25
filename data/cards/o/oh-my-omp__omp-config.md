# oh-my-omp/omp-config

⭐ 18 · TypeScript · 推送 2026-12-24 · [GitHub](https://github.com/oh-my-omp/omp-config) · 个人维护

**为 OMP 编码 agent 提供版本化的配置与插件清单**

本仓库是 Oh My Pi（OMP）编码 agent 的机器配置与插件文件集合，通过更新器应用到 `~/.omp/agent`，由 OMP 每次启动读取。内容包括：harness 配置（模型角色标签、子代理模型绑定、压缩方法顺序、bash 命令重定向模式）、系统提示模板与人格文件、以及多个扩展插件（工具主题改写、系统提示词替换、条件提示片段、仓库规则注入、删除命令拦截与受控 delete 工具、工具策略提醒）。另提供基于 Bun 的 `omp-light` 轻量模式启动器。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `none` | — |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- modelTags 与 task.agentModelOverrides 实现模型角色绑定（如 task:high 绑定 claude、task:mid 绑定 deepseek）
- bashInterceptor 与 delete-guard 拦截 shell 删除命令，仅允许受控 delete 工具进回收站
- 扩展插件在每次 prompt/tool_result 时改写与注入系统提示内容、按路径作用域投放规则文件
- omp-light 轻量模式禁用八个交互/评审类扩展

## 适用场景

- 为团队统一版本化管理 OMP 编码 agent 的配置与提示层
- 在 OMP 中为不同任务角色分配不同模型并控制请求预算
- 阻止模型通过 shell 执行删除命令，统一走受控删除路径

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L5: - **Harness configuration**
> L6:  - `agent/config.yml` — Does: the machine harness config applied to `~/.omp/agent`: model-role labels (`modelTags`),
> L9:  - `agent/omp-light.ts` — Does: a Bun launcher that spawns `omp` with `OMOMP_MODE=light` and `config-light.yml`, pas

## 星数曲线

```mermaid
xychart-beta
    title "oh-my-omp/omp-config 星数(近 3 点)"
    x-axis ["2026-11-26", "2026-12-14", "2026-12-25"]
    y-axis "stars" 16 --> 19
    line [17, 18, 18]
```

2026-11-26 17 → 2026-12-25 18（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-25 · 置信度 high · 依据 README sha `866e5a63eedb` · [字段定义](../../DATASET.md)*
