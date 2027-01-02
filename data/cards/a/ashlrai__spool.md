# ashlrai/spool

⭐ 140 · Rust · MIT · 推送 2027-01-01 · [GitHub](https://github.com/ashlrai/spool) · [官网](https://spoolsf.com) · 个人维护

**编排多个编码 agent 的软件工厂：统一调度并验证产出补丁**

Spool 把用户的编码 agent、订阅额度与本地/云算力汇入一个资源池：接收 bug、测试与预算后自动挑选 worker 执行，检查修复结果并输出 Git patch 供人工审阅。支持接入 Claude Code、Codex 等内置 worker 及 Aider、OpenHands 等项目 worker，跨机器经 SSH 添加节点，经 Tailscale 用手机查看进度；改进循环可自动寻找 bug、提出回归测试并运行项目检查。需 Git 与 Python 3.9+，提供桌面应用与 CLI。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 按预算调度多 agent，失败任务可由另一 worker 接管并传递上下文
- 修复验证机制：测试需在原代码失败、在修复后通过
- 资源池跨机器共享额度，fleet map 显示各机器可运行模型
- 内置 worker 跟踪 Claude/Codex/Devin 等订阅额度与重置时间

## 适用场景

- 把分散在多台电脑上的编码 agent 和订阅额度统一调度
- 给一个 bug 和测试，自动产出可审阅的 Git patch
- 用手机远程查看和暂停 agent 的修复任务

## 场景标签

`多智能体` `编码 Agent` · 领域:Agent 开发

## 证据(README 行号)

> L7: Spool is an open-source software factory for your coding agents. Give it a bug,
> L76: Put your coding agents, plans and local models in one
> L266: - Connect local models through Ollama, LM Studio

## 星数曲线

```mermaid
xychart-beta
    title "ashlrai/spool 星数(近 5 点)"
    x-axis ["2026-12-28", "2026-12-30", "2026-12-31", "2027-01-01", "2027-01-02"]
    y-axis "stars" 0 --> 129
    line [8, 22, 89, 118, 118]
```

2026-12-28 8 → 2027-01-02 118（+110）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-02 · 置信度 high · 依据 README sha `0382a8fab79c` · [字段定义](../../DATASET.md)*
