# JustJoshinYaBud/GPU-Observe

⭐ 5 · Python · GPL-3.0 · 推送 2026-12-09 · [GitHub](https://github.com/JustJoshinYaBud/GPU-Observe) · 个人维护

**Windows 10/11 的 GPU 监控工具：显示 VRAM 归属与运行中 LLM 状态**

一款便携的 Windows GPU 监控应用，读取 NVIDIA/AMD/Intel 硬件广播的传感器数据，按进程拆分 VRAM 占用（含系统 RAM 承载的 Shared GPU memory），并从 llama.cpp 系 /vLLM 的模型服务器读取 KV-cache 占用、吞吐与 GGUF 元数据，绘制模型权重、视觉编码器、draft 模型与 KV cache 在 VRAM 与系统内存间的分布。单 EXE 便携运行，无需管理员权限、内核驱动与遥测。仅支持 Windows 10 (1903+)/11 64 位。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `viral` | GPL-3.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 按进程展示 VRAM 占用，含系统 RAM 承载的 Shared GPU memory 与溢出警告
- 从模型服务器 /slots 或 vLLM /metrics 读取 KV-cache 占用与 token 吞吐
- 模型内存映射：text weights / vision encoder / draft model / KV cache 分别命名
- 支持 NVIDIA/AMD/Intel 与多 GPU，传感器经 LibreHardwareMonitor（NVAPI/ADL/IGCL）读取

## 适用场景

- 查看哪个进程占用 VRAM 以及是否溢出到系统内存
- 排查本地 LLM 为何变慢：多少层在 CPU、KV cache 是否溢出
- 监控多 GPU 系统的传感器、功耗与 PCIe 吞吐

## 场景标签

 · 领域:系统工具/硬件监控

## 证据(README 行号)

> L8: **GPU Observe is a free, open-source GPU monitor for Windows 10 and 11** that
> L30: **LLM Insights** — live KV-cache occupancy and throughput from the model
> L55:  slots and prefix-cache hits from the server's `/slots` (or vLLM's `/metrics`);

## 星数曲线

```mermaid
xychart-beta
    title "JustJoshinYaBud/GPU-Observe 星数(近 3 点)"
    x-axis ["2026-12-05", "2026-12-09", "2026-12-10"]
    y-axis "stars" 3 --> 6
    line [4, 5, 5]
```

2026-12-05 4 → 2026-12-10 5（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-05 · 置信度 mid · 依据 README sha `a4fd46b2dea8` · [字段定义](../../DATASET.md)*
