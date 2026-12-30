# jimdawdy-hub/Local-LLM-Launcher-GUI

⭐ 54 · Python · NOASSERTION · 推送 2026-12-27 · [GitHub](https://github.com/jimdawdy-hub/Local-LLM-Launcher-GUI) · 个人维护

**本地 LLM 运行的硬件感知 GUI 启动面板**

面向不愿记忆命令行参数的本地 LLM 用户，提供浏览器控制面板来下载、配置和运行模型。启动前按本机内存估算并给出红绿灯式建议，支持 llama.cpp、ik_llama.cpp、vLLM、TabbyAPI(ExLlamaV3)、SGLang、TGI、Strata、NInfer、TensorFold 等引擎；Dashboard 可发现终端启动的模型服务、显示 GPU 占用与推理速度，并内置对话、基准测试、设置收藏与 Tailscale 远程访问。依赖 Python 3.10+ 和至少一个已安装引擎。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 启动前按本机内存估算并给出参数建议（traffic-light 指引）
- 支持 9 种本地推理引擎的统一管理与启动
- Dashboard 显示 GPU 内存占用与 prefill/decode 速度，支持内置对话
- Benchmarks 页可对 GGUF 模型跨设置/模型对比速度

## 适用场景

- 不用记命令行参数地在本地跑 LLM
- 在有限显存/内存的机器上反复试配模型参数
- 集中监控和终止占用 GPU 的模型服务
- 通过 Tailscale 在其他设备访问本地模型

## 场景标签

`推理引擎` `模型评测` · 领域:评测与运维

## 证据(README 行号)

> L18: A friendly, browser-based control panel for downloading and running large
> L26: **Launch** checks the model against your computer's memory before you start it.
> L67: 3. **At least one "engine"** — the program that actually runs the model:

## 星数曲线

```mermaid
xychart-beta
    title "jimdawdy-hub/Local-LLM-Launcher-GUI 星数(近 4 点)"
    x-axis ["2026-12-12", "2026-12-24", "2026-12-28", "2026-12-30"]
    y-axis "stars" 50 --> 55
    line [51, 52, 54, 54]
```

2026-12-12 51 → 2026-12-30 54（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-28 · 置信度 mid · 依据 README sha `92e04821aa1c` · [字段定义](../../DATASET.md)*
