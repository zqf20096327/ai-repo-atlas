# maximpri/mlxtop

⭐ 169 · Rust · MIT · 推送 2026-12-23 · [GitHub](https://github.com/maximpri/mlxtop) · 个人维护

**本地 LLM 推理监控工具：定位运行慢的原因**

以 `top` 形式运行的终端仪表盘，读取本机推理引擎的本地 API，并将内存、分页、GPU 负载/功耗/温度与引擎自身报告的 tokens/s 并排展示，用一行文字指出当前瓶颈（如内存不足、换页、首 token 等待）。支持 macOS/Linux/Windows 上的 17 个引擎，提供 Advisor 视图按量化、上下文窗口与 KV cache 组合估算可容纳参数，`mlxtop proxy` 以本地透传代理为不实时上报的引擎补齐速度与队列数据。单二进制文件，无需 sudo 与账号，提示词不出本机。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 单屏展示内存、分页、GPU 与 tokens/s，一行给出瓶颈判定
- Advisor 视图按 quant × context × KV cache 组合给出可运行配置表
- mlxtop proxy 透传代理为静默引擎补齐实时速度与队列读数
- 单二进制、无需 sudo 与账号，读取 17 个引擎

## 适用场景

- 排查本地模型为何变慢（换页、GPU 饱和、首 token 延迟）
- 调参前评估当前机器能容纳的量化与上下文组合
- 多个 agent 共用模型时比较各请求的生成速度
- 验证 prefix caching 是否实际命中

## 场景标签

`LLM 可观测性` · 领域:评测与运维

## 证据(README 行号)

> L5: The `top` for local inference. It shows memory, paging and the GPU next to
> L183: mlxtop finds a running engine by its process and reads its local API. The
> L226: `mlxtop proxy` closes that gap. It is a small pass-through on your machine.

## 星数曲线

```mermaid
xychart-beta
    title "maximpri/mlxtop 星数(近 13 点)"
    x-axis ["2026-11-26", "2026-11-27", "2026-12-02", "2026-12-03", "2026-12-05", "2026-12-09", "2026-12-10", "2026-12-13", "2026-12-15", "2026-12-17", "2026-12-19", "2026-12-24", "2026-12-25"]
    y-axis "stars" 154 --> 170
    line [155, 156, 157, 159, 160, 162, 163, 164, 165, 166, 167, 168, 169]
```

2026-11-26 155 → 2026-12-25 169（+14）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-24 · 置信度 high · 依据 README sha `250b243e8b2f` · [字段定义](../../DATASET.md)*
