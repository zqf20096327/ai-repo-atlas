# rohitxsh/hermes-hive-ops

⭐ 42 · Python · MIT · 推送 2026-12-31 · [GitHub](https://github.com/rohitxsh/hermes-hive-ops) · 个人维护

**把 Hermes Agent 部署成常驻多智能体团队的运维套件**

面向已有 Hermes Agent 安装的一套运维工具包：通过幂等的安装脚本与补丁，把单机 Hermes 变成在 Linux VM 上常驻的多智能体团队——多个 profile 共用一个 Discord 网关、自修复 Kanban、集中的共享规则插件（ops-core）、systemd 模板服务、systemd-creds 密封密钥、每日自检与维护任务。含对 Hermes 本体的补丁列表（随上游修复而退役）和测试脚本；文档声明仅在 Hermes v0.23.0 生产环境验证过。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 幂等安装器，分步执行（patches/config/third-party 等）并保留 *.bak-kit 备份
- 自修复 Kanban：doctor 任务自动修复无需人工的停滞卡片
- systemd-creds 密封密钥管理，密钥不落明文文件
- 每日自检脚本在健康时静默、异常时逐行报告

## 适用场景

- 在一台 Linux VM 上 7x24 运行一组协作的 Hermes 智能体
- 通过 Discord 网关按频道路由多个 agent profile
- Hermes 升级后批量重打补丁并自动检查回归

## 场景标签

`多智能体` · 领域:Agent 开发

## 证据(README 行号)

> L3: **Rohit's opinionated setup for Hermes Agent.** It turns a vanilla
> L4: Hermes install into an always-on team of agents on a small Linux VM: several profiles behind one gateway (Discord),

## 星数曲线

```mermaid
xychart-beta
    title "rohitxsh/hermes-hive-ops 星数(近 5 点)"
    x-axis ["2026-12-05", "2026-12-28", "2026-12-30", "2026-12-31", "2027-01-01"]
    y-axis "stars" 0 --> 45
    line [3, 10, 23, 37, 42]
```

2026-12-05 3 → 2027-01-01 42（+39）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-05 · 置信度 high · 依据 README sha `578fdcfce308` · [字段定义](../../DATASET.md)*
