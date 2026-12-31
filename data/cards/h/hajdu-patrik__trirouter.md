# hajdu-patrik/trirouter

⭐ 143 · Python · NOASSERTION · 推送 2026-12-28 · [GitHub](https://github.com/hajdu-patrik/trirouter) · [官网](https://trirouter.vercel.app) · 个人维护

**为 Claude Code/Codex/Antigravity 做每条提示的路由决策**

trirouter 以 hook/MCP 形式挂在 Claude Code、OpenAI Codex、Google Antigravity 三个工具之前，对每条提示决定使用哪个模型与推理档位、是否并行生成 worker agent（有硬性预算上限）、匹配哪个共享技能、是否属于需确认的不可逆操作以及回答语言。决策可由配置 JEV/TypeSafe 或 OpenRouter key 完成，无 key 时使用内置本地分类器开箱即用。安装需要 Python 3.10+ 与至少一个所支持的 CLI；README 还记录了 hooks 无法切换运行中模型等限制。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 为三条工具链的每条提示做模型/推理档位路由，并通过生成的 worker agent 强制执行
- ~/.skills 共享技能目录，跨工具链接，第三方技能可经 SkillSpector 扫描后进入隔离区
- 无 JEV key 时内置本地分类器决策，可训练本地模型以跳过网络调用
- 提供 trirouter doctor/models/route/quarantine 等 CLI 命令与守护进程模式

## 适用场景

- 在同一台机器上用 Claude Code、Codex、Antigravity 时统一提示路由与成本控制
- 限制每个提示可并行启动的 agent 数量
- 跨三个工具共享同一份 agent 技能目录并对第三方技能做安装审查
- 从手机远程访问开发机、在任意应用中离线语音输入

## 场景标签

`模型网关` · 领域:Agent 开发

## 证据(README 行号)

> L10: **trirouter** runs before every prompt you send to Claude Code, OpenAI Codex or Google Antigravity –
> L21: TypeSafe token or an OpenRouter key; without one a built-in local classifier decides, so everything works out

## 星数曲线

```mermaid
xychart-beta
    title "hajdu-patrik/trirouter 星数(近 24 点)"
    x-axis ["2026-12-02", "2026-12-03", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-30", "2026-12-31"]
    y-axis "stars" 91 --> 147
    line [95, 97, 98, 102, 104, 106, 111, 109, 111, 112, 113, 117, 119, 122, 123, 124, 125, 126, 128, 130, 131, 132, 139, 143]
```

2026-12-02 95 → 2026-12-31 143（+48）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 high · 依据 README sha `4d799376806a` · [字段定义](../../DATASET.md)*
