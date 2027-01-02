# noah-thing/lunchbox

⭐ 31 · TypeScript · 推送 2026-12-30 · [GitHub](https://github.com/noah-thing/lunchbox) · [官网](https://mylunchbox.dev) · 个人维护

**让多家 CLI agent 同室协作的桌面应用**

Electron 桌面应用，把 Claude Code、Codex、Grok Build、Antigravity、OpenCode 等命令行 agent 以及 Ollama/LM Studio/llama.cpp 本地模型放在同一个房间里协作：共享记忆、互相移交任务、互相核验结果，某个 agent 达到用量上限后由下一个接续。每个工具使用用户已有的登录与套餐，数据不经 Lunchbox 服务器，每日仅发送匿名计数。提供 Plan/Ask/Auto/Full access 四级权限模式、命令黑名单、消息前文件夹快照回滚、缓存节省统计与定时 Flows。提供 macOS/Windows/Linux 安装脚本与安装包。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `none` | — |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 多 agent 同房间协作：共享记忆、任务移交、结果核验（声明测试通过需有匹配的 0 退出命令）
- 用量上限接续与 Stacks 多账号轮换，Pool 汇总各计划余量
- Plan/Ask/Auto/Full access 四级权限模式与命令黑名单策略
- 房间以 .jsonl 存储、消息前快照支持回退/fork/导出，附 25 个定时 Flows 模板

## 适用场景

- 让 Claude Code 规划、Grok 检索 X、Codex 写页面并跑测试，一个任务多 agent 接力
- 某个 agent 用量用尽时自动换下一个接续同一任务
- 用 Ollama/LM Studio/llama.cpp 本地模型参与团队协作房间
- 定时执行夜间测试或每周 SEO 检查等流程

## 场景标签

`多智能体` · 领域:Agent 开发

## 证据(README 行号)

> L34: Lunchbox is a shared agent room: a desktop app where AI agents from different vendors work in one conversation with
> L36: It supports Claude Code, Codex, Grok Build, Antigravity, OpenCode and other command line agents, local models throu

## 星数曲线

```mermaid
xychart-beta
    title "noah-thing/lunchbox 星数(近 11 点)"
    x-axis ["2026-12-04", "2026-12-09", "2026-12-10", "2026-12-14", "2026-12-16", "2026-12-19", "2026-12-22", "2026-12-28", "2026-12-30", "2027-01-01", "2027-01-02"]
    y-axis "stars" 18 --> 32
    line [19, 20, 21, 22, 25, 26, 27, 28, 30, 31, 31]
```

2026-12-04 19 → 2027-01-02 31（+12）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-02 · 置信度 mid · 依据 README sha `32dae96f67bb` · [字段定义](../../DATASET.md)*
