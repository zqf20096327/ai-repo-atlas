# lanshi17/dsh-pi

⭐ 4 · TypeScript · MIT · 推送 2026-11-29 · [GitHub](https://github.com/lanshi17/dsh-pi) · 个人维护 · 中文 README

**DeepSeek Harness 代理的 omp 风格终端 TUI 皮肤与扩展**

基于 dsh-TUI 渲染外壳构建的终端界面包，为 DeepSeek Harness 提供按 oh-my-pi 视觉复刻的 profile：omp 主题与品牌欢迎卡、单行状态栏、Pi Hub 侧栏、全屏会话统计、`/pi` 子命令集、持久规则与跨会话记忆（pi_rule/pi_memory 工具）、技能清单与 review/commit/handoff 工作流。通过补丁脚本修改已安装的 dsh-TUI 0.20.x 包，不改动用户现有 profile。需 Node ≥22.19（或 ≥24）与 DSH >=0.2.0-rc.1。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- omp/omp-paper 等多套全键运行时主题与品牌补丁机制
- 持久规则与 agent 跨会话策展记忆（pi_rule / pi_memory 工具与 /pi 命令）
- Pi Hub 侧栏与 /pi stats 全屏仪表盘展示 token、成本、上下文占用
- dsh-pi doctor 安装体检，支持 PASS/WARN/FAIL 与 JSON 输出

## 适用场景

- 为 DeepSeek Harness 终端会话换用 omp 风格界面
- 在多个项目间维护持久规则与会话记忆
- 用 review/commit/handoff 工作流推进代码任务

## 场景标签

 · 领域:开发工具/终端界面

## 证据(README 行号)

> L7: `dsh-pi` is a Pi-profile, oh-my-pi working style, and model toolset for DeepSeek
> L48: `dsh-pi` 是一个基于 dsh-TUI 渲染外壳、按 oh-my-pi（omp）视觉复刻的 TUI，
> L181: dsh-TUI's transcript, editor, model picker, sessions, and keybindings remain

## 星数曲线

```mermaid
xychart-beta
    title "lanshi17/dsh-pi 星数(近 2 点)"
    x-axis ["2026-11-26", "2026-12-02"]
    y-axis "stars" 3 --> 5
    line [4, 4]
```

2026-11-26 4 → 2026-12-02 4（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-30 · 置信度 mid · 依据 README sha `beb8cfce6c79` · [字段定义](../../DATASET.md)*
