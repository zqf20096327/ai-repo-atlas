# KristjanPikhof/Pi-YAML-Hooks

⭐ 18 · TypeScript · MIT · 推送 2026-12-22 · [GitHub](https://github.com/KristjanPikhof/Pi-YAML-Hooks) · [官网](https://npmjs.com/package/pi-yaml-hooks) · 个人维护

**为 Pi/OMP 编码 agent 提供 YAML 钩子自动化配置**

一个以 YAML 文件定义钩子的插件包，可在 Pi 与 Oh My Pi（OMP）两个编码 agent 宿主中使用：支持 shell 命令执行前请求批准、向提示注入项目规则、agent 编辑文件后运行检查、会话空闲时发通知等动作。项目级钩子保存在 .pi/hook 或 .omp/hook 目录，需经 /hooks-trust 信任后生效，Pi 与各 OMP profile 各自维护信任列表。运行要求 macOS/Linux、Node.js 22.19+ 与 bash，OMP 宿主另需 Bun。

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

- 同一份 YAML 钩子文件可同时用于 Pi 和 OMP 宿主
- 支持工具调用拦截/修改、日志记录与提示上下文注入
- 提供 /hooks-status、/hooks-validate、/hooks-trust 等校验与信任机制
- 钩子以用户权限执行命令，按项目与 profile 分离信任列表

## 适用场景

- 在 agent 执行 shell 命令前弹出批准确认
- agent 修改文件后自动运行检查
- 给项目规则注入提示上下文
- 会话空闲时接收系统通知

## 场景标签

`编码 Agent` `工作流自动化` · 领域:效率与自动化

## 证据(README 行号)

> L3: Use the same YAML hooks in Pi and Oh My Pi (OMP). You can ask for approval before a shell command, add project rules
> L11: |Pi|`pi install npm:pi-yaml-hooks`|`~/.pi/agent/hook/hooks.yaml`|
> L12: |OMP|`omp plugin install pi-yaml-hooks`|`~/.omp/agent/hook/hooks.yaml`|

## 星数曲线

```mermaid
xychart-beta
    title "KristjanPikhof/Pi-YAML-Hooks 星数(近 2 点)"
    x-axis ["2026-11-30", "2026-12-29"]
    y-axis "stars" 17 --> 19
    line [18, 18]
```

2026-11-30 18 → 2026-12-29 18（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 high · 依据 README sha `37929146a951` · [字段定义](../../DATASET.md)*
