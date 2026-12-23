# google-deepmind/envlogger

⭐ 138 · Python · Apache-2.0 · 推送 2026-12-15 · [GitHub](https://github.com/google-deepmind/envlogger) · 组织维护

**强化学习轨迹记录库：包装环境保存交互数据**

EnvLogger 是 dm_env.Environment 的包装类，记录智能体与环境的交互并将其作为轨迹写入磁盘，支持按整条、按时间步或按 episode 检索。默认使用 Riegeli 压缩格式后端存储，无需复杂数据集 schema 定义；支持为每步和每个 episode 记录自定义元数据。生成的数据集与 RLDS 兼容，可用 TFDS 直接读取，并提供 legacy TFDS 数据到 Riegeli 格式的转换工具。仅支持 Linux 与 Python 3，核心包不含 tensorflow 依赖。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- dm_env 兼容的一行式包装器，按轨迹/时间步/episode 检索
- 默认 Riegeli 压缩格式后端，轻量外部依赖
- 支持自定义 step 与 episode 元数据回调
- 数据集与 RLDS/TFDS 兼容，附转换工具

## 适用场景

- 记录强化学习实验中智能体与环境的交互轨迹
- 录制人类与环境的交互数据（配合 RLDS Creator）
- 将 legacy TFDS/RLDS 数据集转换为 Riegeli 格式

## 场景标签

`强化学习` `MLOps` · 领域:训练与推理

## 证据(README 行号)

> L3: `EnvLogger` is a standard `dm_env.Environment` class wrapper that
> L4: records interactions between a real environment and an agent. These interactions
> L69: By default, `EnvLogger` uses the `RiegeliBackendWriter`, which efficiently

## 星数曲线

```mermaid
xychart-beta
    title "google-deepmind/envlogger 星数(近 4 点)"
    x-axis ["2026-11-24", "2026-12-02", "2026-12-04", "2026-12-23"]
    y-axis "stars" 135 --> 139
    line [136, 137, 138, 138]
```

2026-11-24 136 → 2026-12-23 138（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 high · 依据 README sha `c797ec71f352` · [字段定义](../../DATASET.md)*
