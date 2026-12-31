# LthreeC/pyruns

⭐ 41 · Python · MIT · 推送 2026-12-29 · [GitHub](https://github.com/LthreeC/pyruns) · [官网](https://lthreec.github.io/pyruns/) · 个人维护 · 中文 README

**给 ML 实验者的批量任务提交与结果跟踪 CLI**

pyruns 是一个 Python 命令行实验管理工具：用 `pyr exec` 提交 Shell 命令或脚本任务，按配置文件自动展开批量任务并并行运行；任务按 project→workspace→task→run 层级落盘，保存命令、参数、环境变量、日志、指标与 artifacts。GPU 队列按卡数、空闲显存、空闲率等待达标后自动启动。提供 Web UI（显式启动）、`diff` 对比输入快照、`record/track` 记录指标、CSV/JSON 导出与 `--json` 机器输出。GPU 队列依赖可选的 GPU 支持，其余功能可在 CPU 上使用。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 从 YAML 配置自动展开批量任务并并行运行（-j）
- --gpu-queue 按卡数/空闲显存/空闲率/时长等待 GPU 达标后自动运行
- Git 式 CLI 命令集与 Web UI 共享同一磁盘状态
- 零侵入 argparse 解析与 pyruns.load()/record()/track() 脚本 API

## 适用场景

- 批量跑超参数网格实验并按任务名查日志、重跑
- 等 GPU 空闲后自动启动训练任务
- 用 diff 对比两次实验的参数与结果
- 在 CI/agent 中通过 --json 输出集成实验流程

## 场景标签

`MLOps` · 领域:训练与推理

## 证据(README 行号)

> L73: - CLI 一次调用完成一件事，适合人、脚本、CI 和 AI agent。
> L72: - `--gpu-queue` 按卡数、每卡空闲显存和空闲率等待 GPU 达标后自动运行。

## 星数曲线

```mermaid
xychart-beta
    title "LthreeC/pyruns 星数(近 7 点)"
    x-axis ["2026-12-01", "2026-12-03", "2026-12-05", "2026-12-10", "2026-12-13", "2026-12-28", "2026-12-31"]
    y-axis "stars" 39 --> 48
    line [47, 46, 43, 41, 40, 41, 41]
```

2026-12-01 47 → 2026-12-31 41（-6）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-28 · 置信度 high · 依据 README sha `1d830179ee25` · [字段定义](../../DATASET.md)*
