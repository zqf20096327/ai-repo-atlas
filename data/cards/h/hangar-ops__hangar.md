# hangar-ops/hangar

⭐ 7 · Rust · Apache-2.0 · 推送 2026-12-31 · [GitHub](https://github.com/hangar-ops/hangar) · [官网](https://hangar-ops.github.io) · 组织维护

**为 Claude Code/Codex 等 AI agent 提供本地化定时自动化管控**

运行于 Mac/Linux 的本地优先控制平面：调度并跟踪用户已有的 AI 编码工具（Claude Code、Codex、Antigravity）的无人值守运行。每次运行被限定在其定义声明的程序、文件夹、主机与连接器权限内；所有对外动作（发信、提交 PR 等）先以待审草稿形式进入 Inbox，由用户批准后按批准文本发出一次。运行与决策记录保存在本机哈希链审计日志中，自动化定义以纯文件形式存放于用户自有目录。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 按定义校验的运行沙箱（Verify safety 预检各工具沙箱）
- 对外动作强制经 Inbox 人工批准后单次发出
- 基于提示注入检测的 tripwire 拦截机制
- 从用户编辑与拒绝中学习规则并经 eval 校验后应用

## 适用场景

- 定时汇总开源拉取请求并向团队发出摘要
- 让 agent 处理邮件列表或收箱内容且发送前人工审批
- 对仓库、文件夹、Google Docs/Confluence 做增量索引检索

## 场景标签

`工作流自动化` · 领域:效率与自动化

## 证据(README 行号)

> L7: Hangar is a local-first control plane for agentic automations, running on your Mac or Linux machine. It schedules an
> L23: - **Confinement it checks rather than assumes:** each run gets only the programs, folders, hosts and connector leve
> L48: Runs need a signed-in AI tool (Claude Code, Codex or Antigravity); the demo needs none. More in Getting started, Us

## 星数曲线

```mermaid
xychart-beta
    title "hangar-ops/hangar 星数(近 3 点)"
    x-axis ["2026-12-30", "2027-01-01", "2027-01-02"]
    y-axis "stars" 5 --> 8
    line [6, 7, 7]
```

2026-12-30 6 → 2027-01-02 7（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-30 · 置信度 high · 依据 README sha `4fb731c7ecee` · [字段定义](../../DATASET.md)*
