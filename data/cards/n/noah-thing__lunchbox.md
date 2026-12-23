# noah-thing/lunchbox

⭐ 27 · TypeScript · 推送 2026-11-27 · [GitHub](https://github.com/noah-thing/lunchbox) · [官网](https://mylunchbox.dev) · 个人维护

**桌面共享 agent 房间：多厂商 CLI agent 协作同一任务**

基于 Electron 的桌面应用，把 Claude Code、Codex、Grok Build、Antigravity、OpenCode 等 CLI agent 与本地模型放进同一会话，共享同一记忆，相互移交任务并校验彼此结果；某个 agent 达到用量上限时由下一个接续。使用用户在各厂商已有的登录与套餐，数据不经 Lunchbox 服务器。提供 Pool 用量汇总、缓存优化 Savings、25 个 Flows 定时任务模板、四级权限模式与命令拦截规则。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `none` | — |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 多厂商 agent 同房间协作，共享版本化记忆块，按增量发送
- 用量上限自动切换接续 agent 并交接任务简报
- Proof 机制要求测试通过声明附带修改后的 0 退出运行记录
- Plan/Ask/Auto/Full access 四级模式与 `rm -rf ~` 等命令拦截

## 适用场景

- 让 Claude、Grok、Codex 在同一任务上分工协作并互相校验
- 本地模型（Ollama/LM Studio/llama.cpp）与云端 agent 混合编队
- 按日程自动运行夜间测试、SEO 检查等定时流程
- 汇总各订阅套餐与 API key 的用量与重置时间

## 场景标签

`多智能体` `编码 Agent` · 领域:Agent 开发

## 证据(README 行号)

> L34: Lunchbox is a shared agent room: a desktop app where AI agents from different vendors work in one conversation with
> L36: It supports Claude Code, Codex, Grok Build, Antigravity, OpenCode and other command line agents, local models throu

## 星数曲线

```mermaid
xychart-beta
    title "noah-thing/lunchbox 星数(近 10 点)"
    x-axis ["2026-11-24", "2026-11-26", "2026-11-28", "2026-12-09", "2026-12-10", "2026-12-14", "2026-12-16", "2026-12-19", "2026-12-22", "2026-12-23"]
    y-axis "stars" 15 --> 28
    line [16, 18, 19, 20, 21, 22, 25, 26, 27, 27]
```

2026-11-24 16 → 2026-12-23 27（+11）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 mid · 依据 README sha `8233732bc219` · [字段定义](../../DATASET.md)*
