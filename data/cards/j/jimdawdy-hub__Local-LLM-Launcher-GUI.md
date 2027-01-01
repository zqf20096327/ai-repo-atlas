# jimdawdy-hub/Local-LLM-Launcher-GUI

⭐ 54 · Python · NOASSERTION · 推送 2026-12-30 · [GitHub](https://github.com/jimdawdy-hub/Local-LLM-Launcher-GUI) · 个人维护

**本地 LLM 运行引擎的图形控制面板：降低参数配置门槛**

基于浏览器的本地 LLM 启动器 GUI，统一管理 llama.cpp、vLLM、SGLang、TabbyAPI、TGI 等推理引擎。启动前按可用内存检查模型并给出预设建议，提供模型下载（含内存预估）、基准测试、GPU 内存仪表、终端内已启动服务的检测与内置聊天。面向不想记忆命令行参数的用户。要求 Python 3.10+ 与至少一个推理引擎；服务默认仅监听本机回环地址。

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

- 启动前按硬件内存检查模型并给出设置建议
- 支持 8 种推理引擎（llama.cpp/ik_llama.cpp/vLLM/TabbyAPI/SGLang/TGI/Strata/NInfer/TensorFold）
- GGUF 基准测试比较各模型/设置的生成速度
- Dashboard 检测外部引擎进程并显示各 GPU 内存占用

## 适用场景

- 在一台机器上统一下载、启动和管理多个本地 LLM 推理服务
- 避免逐个试错地调整引擎启动参数
- 在 Apple Silicon 或 NVIDIA GPU 上运行本地模型

## 场景标签

`推理引擎` · 领域:训练与推理

## 证据(README 行号)

> L18: A friendly, browser-based control panel for downloading and running large
> L67: 3. **At least one "engine"** — the program that actually runs the model:

## 星数曲线

```mermaid
xychart-beta
    title "jimdawdy-hub/Local-LLM-Launcher-GUI 星数(近 4 点)"
    x-axis ["2026-12-12", "2026-12-24", "2026-12-28", "2027-01-01"]
    y-axis "stars" 50 --> 55
    line [51, 52, 54, 54]
```

2026-12-12 51 → 2027-01-01 54（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-01 · 置信度 mid · 依据 README sha `1a146bb3dd36` · [字段定义](../../DATASET.md)*
