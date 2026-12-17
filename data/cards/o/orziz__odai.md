# orziz/odai

⭐ 131 · JavaScript · MIT · 推送 2026-12-15 · [GitHub](https://github.com/orziz/odai) · 个人维护 · 中文 README

**给 AI agent 提供任务治理框架：核验事实、守住授权边界到验收交付**

odai 以 skill 形式为 AI 助手提供共享的工作规范：用户定义目标与权衡，助手在授权范围内核验事实、规划执行并验证结果，避免未经验证即声称完成。通过 npx skills 安装为独立治理技能，可选的 odai-orchestration 增加责任预设与宿主路由适配；另提供 DSH 集成包（odai-dsh-plugin/odai-dsh-agent）与 provider 无关的 odai-cli。会话连续性默认依赖宿主记忆与权限，本地实验性连续层默认关闭。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- npx skills 一条命令安装为可被 /odai 调用的治理技能
- 证据驱动的任务执行：验证后才声明完成，越权即停
- DSH 插件与 Agent 两种集成包，含中文 Control Center
- 可选的 writer/creative 等责任预设与子代理只读分发

## 适用场景

- 让 coding agent 在授权边界内执行任务并给出可验证交付
- 多助手协作时共享偏好、未完成工作与经验记录
- 对 agent 的规划/评审/写作环节做责任路由与模型调度

## 场景标签

`编码 Agent` `Agent 框架` · 领域:Agent 开发

## 证据(README 行号)

> L7: `odai` gives AI assistants a shared way to work. You choose the outcome and tradeoffs. The assistant checks the fact
> L63: npx skills add https://github.com/orziz/odai --skill odai
> L87: ### DeepSeek Harness packages

## 星数曲线

```mermaid
xychart-beta
    title "orziz/odai 星数(近 4 点)"
    x-axis ["2026-11-18", "2026-11-20", "2026-11-26", "2026-12-17"]
    y-axis "stars" 130 --> 134
    line [133, 132, 131, 131]
```

2026-11-18 133 → 2026-12-17 131（-2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 high · 依据 README sha `be0d29b73201` · [字段定义](../../DATASET.md)*
