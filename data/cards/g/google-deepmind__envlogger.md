# google-deepmind/envlogger

⭐ 138 · Python · Apache-2.0 · 推送 2026-12-06 · [GitHub](https://github.com/google-deepmind/envlogger) · 组织维护

**给强化学习研究者记录环境交互轨迹的工具**

EnvLogger 是 dm_env.Environment 的包装类，记录智能体与环境的交互并保存为轨迹文件，支持按整段、单时间步或 episode 检索；可附加 step/episode 级元数据。默认使用 Riegeli 压缩格式存储，生成的数据集兼容 RLDS/TFDS，并提供 TFDS 到 Riegeli 的转换工具（不在 PyPI 包内）。仅支持 Linux 与 Python 3，运行时依赖 GMP 库，源码构建需 Bazel；包装环境每步增加约 2 毫秒开销。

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

- dm_env 包装类，记录并按时间步/episode 检索轨迹
- 默认 Riegeli 压缩格式存储，兼容 RLDS/TFDS 数据集
- 支持自定义 step 与 episode 级元数据回调
- 提供 Docker 镜像运行测试

## 适用场景

- 保存强化学习训练中智能体与环境的交互数据
- 录制人类操作环境的数据（配合 RLDS Creator）
- 将旧 TFDS/RLDS 数据集转换为 Riegeli 格式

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
    x-axis ["2026-11-08", "2026-12-02", "2026-12-04", "2026-12-08"]
    y-axis "stars" 135 --> 139
    line [136, 137, 138, 138]
```

2026-11-08 136 → 2026-12-08 138（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-05 · 置信度 high · 依据 README sha `1001ba41d20d` · [字段定义](../../DATASET.md)*
