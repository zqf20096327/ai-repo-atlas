# aacero/strata-tui

⭐ 5 · Python · MIT · 推送 2026-12-26 · [GitHub](https://github.com/aacero/strata-tui) · 个人维护

**终端实时仪表盘：监控多台 LLM 推理服务器与 GPU 遥测**

基于 HTTP 轮询的终端 TUI 监控工具，面向推理服务运维者：自动检测 Strata、llama.cpp、vLLM/SGLang、Ollama 四类后端，提供多机 Fleet 总览、单机深度视图（活跃 /slots、KV/prompt 缓存复用、思考/回答实时尾迹）、跨平台 AMD Strix Halo GTT/SCLK、NVIDIA 及主机 CPU/RAM/磁盘遥测。支持 servers.toml 保存机队配置、--demo 无服务器演示、--once 单次快照，并内置只读 GPU agent 导出器可注册为 systemd 用户服务。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 自动检测并监控 Strata / llama.cpp / vLLM / SGLang / Ollama 后端
- 多服务器 Fleet 总览与混合引擎并发轮询
- AMD Strix Halo GTT 池与 SCLK、NVIDIA VRAM、主机 CPU/RAM/磁盘遥测
- 内置 stdlib-only 只读 --gpu-agent 导出器与 systemd 单元

## 适用场景

- 在一块屏幕上监控家庭实验室多台异构推理服务器
- 通过 SSH 用 --once 快速查看单节点推理状态
- 跟踪 AMD Strix Halo 统一内存 GPU 占用与缓存复用率

## 场景标签

 · 领域:运维监控/LLM 基础设施

## 证据(README 行号)

> L10: Real-time terminal dashboard for monitoring one or many inference servers over HTTP — supporting **Strata**, **`lla
> L46: `strata-tui` gives operators a dense, `btop`-style single-screen view and multi-box homelab visibility across heter
> L121: On unified-memory AMD APUs (like Ryzen AI MAX+ 395 / Radeon 8060S), Linux exposes the real unified GPU pool via `/

## 星数曲线

```mermaid
xychart-beta
    title "aacero/strata-tui 星数(近 3 点)"
    x-axis ["2026-12-14", "2026-12-28", "2027-01-02"]
    y-axis "stars" 2 --> 6
    line [3, 5, 5]
```

2026-12-14 3 → 2027-01-02 5（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-15 · 置信度 high · 依据 README sha `971d8e263508` · [字段定义](../../DATASET.md)*
