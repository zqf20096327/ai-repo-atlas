# qybaihe/mu

⭐ 632 · TypeScript · MIT · 推送 2026-12-24 · [GitHub](https://github.com/qybaihe/mu) · [官网](https://usemu.dev) · 个人维护 · 中文 README

**给编码 agent 的判定内核：小模型接管 yes/no 决策**

mu 是建立在 pi 之上的编码 agent 判定层，把 agent 循环中 41 类是/否决策点交给一个小型 judge 模型处理，覆盖输入分类、上下文进出、命令审批、提示注入筛查、任务漂移与完成判定等。判定结果写入本地 ledger，可按决策点设为 active/shadow/off，默认 Judge 模式放行明确需要的命令、其余询问用户。以 CLI（npm 包，Node.js 22.19+）和 macOS/Windows/Linux 桌面应用两种形态提供，默认 judge 为 TypeSafe 托管的 Jev，可替换为本地模型或其他 LLM。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 41 个决策点由小模型 judge 逐一回答，34 个默认自动执行
- tool.injection/tool.description 在内容进入模型前筛查提示注入
- 每个判定写入本地 ledger，决策点支持 shadow 模式对比 judge
- judge 可替换：Jev、本地 mude、Hugging Face 模型或任意 LLM

## 适用场景

- 减少编码 agent 会话中被自动点掉的审批弹窗
- 截断测试日志等长输出以节省 token 与注意力
- 捕获中途停止或未验证就宣告完成的 agent 运行

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L4:  Most of what a coding agent decides isn't code. It's yes/no calls, and mu hands 41 kinds of them to a small model. 
> L27: Asking the main model each of these costs tokens and its attention, and fixed rules get them wrong too often. mu as
> L29: mu comes as a command-line tool, `mu`, which does everything pi does and adds the judgment kernel, and as a desktop

## 星数曲线

```mermaid
xychart-beta
    title "qybaihe/mu 星数(近 16 点)"
    x-axis ["2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-06", "2026-12-10", "2026-12-14", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-21", "2026-12-22", "2026-12-25"]
    y-axis "stars" 618 --> 634
    line [619, 620, 621, 623, 625, 626, 627, 628, 629, 628, 629, 630, 632, 631, 633, 632]
```

2026-11-26 619 → 2026-12-25 632（+13）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-25 · 置信度 high · 依据 README sha `ec43262b938b` · [字段定义](../../DATASET.md)*
