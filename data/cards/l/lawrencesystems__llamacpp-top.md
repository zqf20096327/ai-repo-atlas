# lawrencesystems/llamacpp-top

⭐ 21 · Python · MIT · 推送 2026-12-27 · [GitHub](https://github.com/lawrencesystems/llamacpp-top) · 个人维护

**llama.cpp 服务器的终端 top 式监控仪表盘**

单文件 Python TUI 工具，读取 llama-server 自身的 HTTP API（/v1/models、/metrics、/slots）与主机 sysfs/hwmon 传感器，在终端绘制仪表盘：多常驻模型的路由模式支持、每槽上下文占用与吞吐、投机解码各 draft 位置的接受率、GPU/CPU/RAM 硬件遥测、服务日志尾部与调优提示。标准库实现、无依赖、不占额外端口；支持 --once/--json/--raw 脚本化输出。需服务器以 --metrics 启动；硬件面板限 Linux/macOS，AMD/NVIDIA 为尽力而为支持。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 路由模式下按 ?model= 采集每个常驻模型的 /metrics 与 /slots
- 投机解码按 draft 位置拆分的接受率统计
- GPU 负载、GTT/VRAM、时钟、功耗、温度等硬件遥测
- --once/--json/--raw/--frames 脚本化与 82 个单元测试

## 适用场景

- 监控运行多模型的 llama-server 路由实例
- 调参投机解码时观察各位置接受率
- 脚本或 cron 中以 JSON 快照采集服务器指标

## 场景标签

`LLM 可观测性` `推理引擎` · 领域:评测与运维

## 证据(README 行号)

> L3: A `top`-style terminal dashboard for **llama.cpp** servers — single-model and
> L71: - A `llama-server` started with **`--metrics`** (see Troubleshooting)
> L174: |`/v1/models`|loaded/unloaded state, per-model `context_length`, tags, **input modalities**, and each model's **ef

## 星数曲线

```mermaid
xychart-beta
    title "lawrencesystems/llamacpp-top 星数(近 4 点)"
    x-axis ["2026-12-25", "2026-12-26", "2026-12-27", "2026-12-28"]
    y-axis "stars" 2 --> 22
    line [3, 6, 13, 21]
```

2026-12-25 3 → 2026-12-28 21（+18）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-24 · 置信度 high · 依据 README sha `76e20264815e` · [字段定义](../../DATASET.md)*
