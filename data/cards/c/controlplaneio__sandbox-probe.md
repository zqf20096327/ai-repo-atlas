# controlplaneio/sandbox-probe

⭐ 30 · Go · Apache-2.0 · 推送 2026-12-21 · [GitHub](https://github.com/controlplaneio/sandbox-probe) · [官网](https://control-plane.io) · 组织维护

**探测 AI 编码代理沙箱边界的 Go 静态二进制安全审计工具**

一个放进沙箱内部运行的单一静态 Go 二进制：按任务注册表顺序执行 14 个探测任务（baseline/ps 两个任务集），记录内核实际允许的动作——可读敏感路径、可写路径、DNS/网络连通性、本地端口、Unix socket 与 Windows 命名管道、进程、挂载卷、UID 上下文、环境变量中的密钥形态值、沙箱指纹——输出稳定 finding_type 的 JSON 报告，用于跨沙箱 diff 对比与策略调整前后验证。配套 seed/cleanup 机制种植并清理诱饵 socket 与进程，支持 YAML 自定义路径边界期望。面向需要在代理上线前核实沙箱收紧程度的安全与平台团队。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 14 个确定性探测任务，输出稳定 finding_type 的 JSON 报告，可跨沙箱与跨版本对比
- 检测敏感路径可读性、元数据服务可达性（169.254.169.254）、IPC socket、环境变量密钥形态等约 20 类 finding
- seed/cleanup 软种植诱饵（bound socket、命名进程），幂等清理且不触碰已被占用的目标
- YAML 自定义路径边界期望，配合 --config 做策略断言

## 适用场景

- 评估团队使用的 AI 编码代理沙箱实际能读写/访问什么
- 调整 Landlock/seccomp/容器策略前后对比验证规则是否生效
- 每次代理发版时跑探测，发现沙箱边界回宽即告警
- 用同一探针在不同沙箱下产出可横向对比的报告矩阵

## 场景标签

`网络安全` · 领域:学习与行业

## 证据(README 行号)

> L5: `sandbox-probe` is a single static Go binary you drop *inside* the sandbox — Claude Code, Gemini CLI, `nono`, a cont
> L15: - **Assessing an AI coding agent's blast radius.** You let developers use Claude Code, Gemini CLI, or similar; you 

## 星数曲线

```mermaid
xychart-beta
    title "controlplaneio/sandbox-probe 星数(近 5 点)"
    x-axis ["2026-11-25", "2026-11-27", "2026-12-21", "2026-12-22", "2026-12-24"]
    y-axis "stars" 26 --> 31
    line [27, 28, 29, 30, 30]
```

2026-11-25 27 → 2026-12-24 30（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `86267a662b92` · [字段定义](../../DATASET.md)*
