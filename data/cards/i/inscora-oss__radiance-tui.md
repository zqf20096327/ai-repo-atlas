# inscora-oss/radiance-tui

⭐ 3 · Rust · MIT · 推送 2026-11-12 · [GitHub](https://github.com/inscora-oss/radiance-tui) · 个人维护

**Linux 终端下实时展示 radiance 推理引擎统计的 TUI 仪表盘**

用 Rust + ratatui 构建的终端仪表盘，每秒刷新，读取 radiance 引擎的 /health 与 /stats 接口（需 ≥1.17，stats 需 bearer key），展示运行/等待/队列深度、decode 与 prefill 的 tok/s 火花线（4 Hz 采样、峰值保持衰减）、KV cache 利用率与命中率、MoE 专家驻留与迁移、逐 GPU VRAM 条以及逐请求表格（TTFT、prefill 耗时、逐请求 tok/s 等）。支持 --once 输出单次快照供脚本/cron 使用，快捷键 q/space/s 控制退出、冻结与手动轮询；字段缺失时降级显示，401 显示帮助弹窗。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 每秒刷新的终端仪表盘：队列、decode/prefill 吞吐火花线、KV cache、MoE 专家、逐 GPU VRAM、逐请求表格
- --once 单次快照模式，可用于脚本/cron
- 轮询间隔可调（默认 250 ms），key 支持 $RADIANCE_API_KEY 环境变量
- Arch Linux 离线打包脚本（vendored crates）

## 适用场景

- 在终端实时观察 radiance 引擎的吞吐与队列状态
- 排查 KV cache 利用率与 MoE 专家饥饿问题
- 用 cron/脚本定期采集引擎状态快照

## 场景标签

`LLM 可观测性` · 领域:评测与运维

## 证据(README 行号)

> L3: Live radiance engine stats in the Linux console — a terminal dashboard in the
> L55: - `GET /health` (unauthenticated) — liveness, model, in-flight/queue
> L56: - `GET /stats` (bearer key) — everything else, JSON (radiance ≥ 1.17)

## 星数曲线

```mermaid
xychart-beta
    title "inscora-oss/radiance-tui 星数(近 2 点)"
    x-axis ["2026-12-07", "2026-12-12"]
    y-axis "stars" 2 --> 4
    line [3, 3]
```

2026-12-07 3 → 2026-12-12 3（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-07 · 置信度 high · 依据 README sha `6539681b5481` · [字段定义](../../DATASET.md)*
