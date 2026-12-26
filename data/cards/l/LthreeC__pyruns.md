# LthreeC/pyruns

⭐ 40 · Python · MIT · 推送 2026-12-14 · [GitHub](https://github.com/LthreeC/pyruns) · [官网](https://lthreec.github.io/pyruns/) · 个人维护 · 中文 README

**给 ML 研究者的批量实验 CLI：排队跑任务并追踪结果**

轻量级 Python CLI 批量实验管理器：从 argparse 脚本或 YAML 配置自动生成任务，按配置批量展开并并行运行（-j 参数），以 project→workspace→task→run 层级将命令、参数、环境变量、日志、指标和 artifacts 落盘保存。支持 --gpu-queue 按卡数、空闲显存与空闲率等待 GPU 达标后自动启动，提供实时监控 Web UI（图表、运行对比、笔记）与 CSV/JSON 导出。通过 pip 安装，任务按名称精确引用，支持软删除与恢复。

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

- --gpu-queue 五项条件（卡数/显存/空闲率/持续秒/排队上限）等卡自动启动
- Git 式 CLI 与显式启动的 Web UI 共享磁盘状态
- 零侵入 argparse 解析脚本参数生成配置模板
- --json 机器输出供脚本、CI 和 AI agent 使用

## 适用场景

- 训练命令提交后台排队，等 GPU 空出来自动开跑
- 用 pyr diff 对比两次实验的参数快照
- Web UI 中查看训练曲线与多 seed 均值标准差
- CI 或 agent 通过 JSON 输出自动化提交与查询任务

## 场景标签

`MLOps` · 领域:训练与推理

## 证据(README 行号)

> L12: **GPU 空出来就自动开跑，跑完能查到当时的参数。** 用 `pyr exec` 提交已有的训练命令，在后台等卡，按任务名查日志、重跑。Python 配置任务还会保留每次启动的输入快照，方便用 `pyr diff` 对比两次实验
> L72: - `--gpu-queue` 按卡数、每卡空闲显存和空闲率等待 GPU 达标后自动运行。
> L73: - CLI 一次调用完成一件事，适合人、脚本、CI 和 AI agent。

## 星数曲线

```mermaid
xychart-beta
    title "LthreeC/pyruns 星数(近 6 点)"
    x-axis ["2026-11-27", "2026-12-03", "2026-12-05", "2026-12-10", "2026-12-13", "2026-12-26"]
    y-axis "stars" 39 --> 48
    line [47, 46, 43, 41, 40, 40]
```

2026-11-27 47 → 2026-12-26 40（-7）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `785364d929bf` · [字段定义](../../DATASET.md)*
