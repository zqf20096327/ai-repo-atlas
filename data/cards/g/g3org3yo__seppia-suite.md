# g3org3yo/seppia-suite

⭐ 4 · Python · MIT · 推送 2026-12-25 · [GitHub](https://github.com/g3org3yo/seppia-suite) · 个人维护

**本地 seppia 引擎的启动器与实时遥测面板：tok/s、TTFT、VRAM 逐请求监控**

为官方 seppia 单文件 Qwen 引擎提供的伴随工具：FastAPI 监督进程加浏览器面板，负责启动/停止引擎、经引擎流式对话，并按请求记录解码速度、TTFT、显存、GPU 温度/功耗与 KV-cache 复用。采用零修改包裹，不触碰引擎文件，升级官方引擎即文件替换。通过 Windows Job Object 与页面心跳实现关标签即释放显存。仅支持 Windows 10/11 x64，面板 API 无鉴权、仅绑定 127.0.0.1。附带 Q6_K LoRA 合并工具与 109 个纯 Python 测试。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | `gpu-8g` | |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 逐请求遥测：tok/s、TTFT、VRAM、GPU 温度/功耗/频率、KV-cache 复用
- 六档 GPU 预设（8→32 GB VRAM）对应 Qwen4-35B-A3B
- Windows Job Object + 心跳：关标签释放引擎显存，杀监督进程即杀引擎
- 零修改包裹设计：更新官方引擎为纯文件替换

## 适用场景

- 在 Windows 本地运行 seppia 引擎并监控每次请求的性能指标
- 按显卡显存档位选择对应的 Qwen4-35B-A3B 启动预设
- 避免关闭面板后引擎进程残留占用约 21 GiB 显存

## 场景标签

`LLM 可观测性` · 领域:评测与运维

## 证据(README 行号)

> L6: A **companion app** for the official seppia engine
> L25: **TL;DR** — point the official seppia engine at a browser: start/stop it, pick a GPU preset,
> L31: - 🚀 **Launcher** — start / stop / restart the engine from the dashboard, or zero-window via `.vbs`

## 星数曲线

```mermaid
xychart-beta
    title "g3org3yo/seppia-suite 星数(近 3 点)"
    x-axis ["2026-12-27", "2026-12-30", "2027-01-01"]
    y-axis "stars" 2 --> 5
    line [3, 4, 4]
```

2026-12-27 3 → 2027-01-01 4（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 mid · 依据 README sha `d1f6292b7721` · [字段定义](../../DATASET.md)*
