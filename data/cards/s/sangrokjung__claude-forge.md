# sangrokjung/claude-forge

⭐ 913 · Shell · MIT · 推送 2027-01-01 · [GitHub](https://github.com/sangrokjung/claude-forge) · [官网](https://sangrokjung.github.io/claude-forge) · 个人维护

**为 Claude Code 终端 AI 编码助手提供 agents/commands/skills/hooks 配置包**

面向 Claude Code 的一体化配置扩展包：安装后为该终端 AI 编码助手添加 16 个专职子代理（规划、安全审查、TDD、对抗审查等）、35 个斜杠命令、33 个技能流程、22 个后台安全钩子（拦截泄露密码、危险命令、API 错误自动恢复等）、14 条规则文件和 4 个 MCP 外部工具连接（Playwright、context7、jina-reader、Chrome DevTools）。v4.0 引入 maker≠checker 的对抗验证循环。提供插件安装与完整脚本安装两种方式，支持 Windows PowerShell 安装脚本。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 16 个专职子代理可并行委派（planner/security-reviewer/adversarial-reviewer 等）
- 22 个后台安全钩子覆盖 21 个生命周期事件，拦截危险操作
- v4.0 对抗验证循环：独立第二代理复核行为变更，不接触第一代理的推理
- 4 个 MCP 连接：浏览器自动化、实时文档检索、网页读取、性能审计

## 适用场景

- 为 Claude Code 一次性配置完整的开发工作流与安全检查
- 需要代码审查、安全扫描、TDD 流程的团队开发场景
- 将重复任务固化为可复用的斜杠命令

## 场景标签

`编码 Agent` `代码审查` · 领域:编码与开发

## 证据(README 行号)

> L10:  oh-my-zsh for Claude Code — one install, full professional kit
> L44: Claude Forge is the **equipment pack** for that assistant. One install gives it:
> L87: git clone --recurse-submodules https://github.com/sangrokjung/claude-forge.git ~/claude-forge && ~/claude-forge/ins

## 星数曲线

```mermaid
xychart-beta
    title "sangrokjung/claude-forge 星数(近 18 点)"
    x-axis ["2026-12-04", "2026-12-06", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-26", "2027-01-02"]
    y-axis "stars" 886 --> 914
    line [888, 890, 891, 893, 896, 898, 903, 905, 907, 908, 910, 906, 908, 909, 910, 911, 912, 912]
```

2026-12-04 888 → 2027-01-02 912（+24）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-02 · 置信度 high · 依据 README sha `832a60ce399b` · [字段定义](../../DATASET.md)*
