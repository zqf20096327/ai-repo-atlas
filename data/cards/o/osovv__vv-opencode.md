# osovv/vv-opencode

⭐ 19 · TypeScript · MIT · 推送 2026-12-23 · [GitHub](https://github.com/osovv/vv-opencode) · [官网](https://www.npmjs.com/package/@osovv/vv-opencode) · 个人维护

**OpenCode 的规范先行 agentic 开发层：八插件+CLI**

为 OpenCode 2.x 主机提供的一层集成：通过 `vvoc` CLI 安装 8 个服务端插件、一个 TUI 扩展和两个技能，提供控制器/实现者/审查者的多 agent 分工与独立代码审查、可移植的模型角色（按机器或项目映射到具体模型）、按模型族路由的编辑工具，以及上下文检查、空闲压缩和 Guardian 低风险权限自动批准等长时运行机制。需要 Bun 与 OpenCode 2.5.1–3.0 主机；3.0 起默认的预热与空闲决策可能在后台产生模型调用费用，可通过 vvoc.json 关闭。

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

- vv-controller/vv-implementer/vv-reviewer 的多 agent 分工与独立审查
- 可移植模型角色（vv-role:smart/fast），按机器或项目映射到具体模型
- 按模型族路由的 hashline_edit 编辑工具，可覆盖单模型
- Guardian 低风险权限自动批准与空闲压缩等长时运行机制

## 适用场景

- 在 OpenCode 中建立带独立审查环节的开发工作流
- 多台机器或多个项目间统一 agent 配置并一键切换模型栈
- 长时间 agentic 任务中的上下文检查点与压缩管理

## 场景标签

`Agent 框架` `多智能体` `提示工程` · 领域:Agent 开发

## 证据(README 行号)

> L3: **An OpenCode integration for native agents, independent review, portable model roles and safer tools.** The `vvoc` 
> L26: Use Bun and a supported OpenCode 2.x host. Check the host you already have with
> L100: independent. VVOC uses schema v4 and requires stable OpenCode `>=2.5.1 <3.0.0`.

## 星数曲线

```mermaid
xychart-beta
    title "osovv/vv-opencode 星数(近 4 点)"
    x-axis ["2026-11-25", "2026-11-28", "2026-12-18", "2026-12-24"]
    y-axis "stars" 16 --> 20
    line [17, 18, 19, 19]
```

2026-11-25 17 → 2026-12-24 19（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-21 · 置信度 high · 依据 README sha `b745f1c61975` · [字段定义](../../DATASET.md)*
