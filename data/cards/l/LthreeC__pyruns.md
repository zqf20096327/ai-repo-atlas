# LthreeC/pyruns

⭐ 41 · Python · MIT · 推送 2026-12-29 · [GitHub](https://github.com/LthreeC/pyruns) · [官网](https://lthreec.github.io/pyruns/) · 个人维护 · 中文 README

**给训练实验做批量提交、GPU 排队与结果跟踪的 CLI**

Pyruns 是一个 Python CLI 实验管理工具：用 `pyr exec` 提交已有训练命令，支持从 YAML/argparse 自动展开批量任务、并行运行，并将命令、参数、环境变量、日志、指标与 artifacts 落盘到 `project -> workspace -> task -> run` 目录结构。`--gpu-queue` 可按卡数、空闲显存与空闲率等待 GPU 达标后自动启动。提供可选 Web UI（`pyr ui`）做监控、图表与运行对比，支持 `record`/`track` 脚本内 API、CSV/JSON 导出与软删除恢复。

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

- `--gpu-queue` 按卡数、空闲显存与空闲率自动排队启动任务
- 从 YAML 配置或 argparse 脚本自动生成批量任务并并行运行
- 命令、参数、环境变量、日志与指标统一落盘，`diff` 对比两次实验
- 可选 Web UI 与 CLI 共享磁盘状态，提供曲线对比与 CSV 导出

## 适用场景

- 多组超参数批量跑训练并保留每轮日志和参数
- 多张 GPU 排队等显存空闲后自动启动训练
- 用 Web UI 监控训练曲线并对比不同 seed 的结果

## 场景标签

`MLOps` · 领域:训练与推理

## 证据(README 行号)

> L12: **GPU 空出来就自动开跑，跑完能查到当时的参数。** 用 `pyr exec` 提交已有的训练命令，在后台等卡，按任务名查日志、重跑。Python 配置任务还会保留每次启动的输入快照，方便用 `pyr diff` 对比两次实验
> L72: - `--gpu-queue` 按卡数、每卡空闲显存和空闲率等待 GPU 达标后自动运行。
> L273: ### Script Workspace

## 星数曲线

```mermaid
xychart-beta
    title "LthreeC/pyruns 星数(近 6 点)"
    x-axis ["2026-12-03", "2026-12-05", "2026-12-10", "2026-12-13", "2026-12-28", "2027-01-02"]
    y-axis "stars" 39 --> 47
    line [46, 43, 41, 40, 41, 41]
```

2026-12-03 46 → 2027-01-02 41（-5）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-02 · 置信度 mid · 依据 README sha `221a04296d19` · [字段定义](../../DATASET.md)*
