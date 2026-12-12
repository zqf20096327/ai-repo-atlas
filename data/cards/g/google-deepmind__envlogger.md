# google-deepmind/envlogger

⭐ 138 · Python · Apache-2.0 · 推送 2026-12-11 · [GitHub](https://github.com/google-deepmind/envlogger) · 组织维护

**给强化学习研究者记录与环境交互轨迹的包装器**

EnvLogger 是 dm_env.Environment 的标准包装类，记录智能体与真实环境的交互，将轨迹以压缩 Riegeli 格式写入磁盘，可按整条轨迹、单个时间步或特定 episode 读取。支持自定义 step/episode 元数据回调、附带 Reader 读取接口，生成的数据集兼容 RLDS/TFDS，并提供 TFDS 到 Riegeli 格式的独立转换工具。仅支持 Linux 与 Python 3，运行时需 GMP 库。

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

- dm_env 包装器，按轨迹/时间步/episode 读取记录
- 默认 Riegeli 后端压缩存储，无需复杂数据集 schema
- step 与 episode 级自定义元数据回调
- 数据集兼容 RLDS/TFDS，附带格式转换工具

## 适用场景

- 训练强化学习智能体时记录交互轨迹供回放分析
- 记录人类与环境的交互数据（配合 RLDS Creator）
- 将旧 TFDS/RLDS 数据集转为 Riegeli 格式

## 场景标签

`强化学习` · 领域:训练与推理

## 证据(README 行号)

> L3: `EnvLogger` is a standard `dm_env.Environment` class wrapper that
> L69: By default, `EnvLogger` uses the `RiegeliBackendWriter`, which efficiently

## 星数曲线

```mermaid
xychart-beta
    title "google-deepmind/envlogger 星数(近 4 点)"
    x-axis ["2026-11-13", "2026-12-02", "2026-12-04", "2026-12-12"]
    y-axis "stars" 135 --> 139
    line [136, 137, 138, 138]
```

2026-11-13 136 → 2026-12-12 138（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-09 · 置信度 high · 依据 README sha `217310b73da3` · [字段定义](../../DATASET.md)*
