# jimdawdy-hub/Local-LLM-Launcher-GUI

⭐ 52 · Python · NOASSERTION · 推送 2026-12-22 · [GitHub](https://github.com/jimdawdy-hub/Local-LLM-Launcher-GUI) · 个人维护

**本地 LLM 启动器 GUI：为多种推理引擎提供硬件感知引导**

基于浏览器的本地大模型启动与控制面板，支持 llama.cpp、ik_llama.cpp、vLLM、ExLlamaV3（TabbyAPI）、SGLang 和 Hugging Face TGI 六种引擎。核心机制是按用户实际硬件对每个启动参数做 🟢/🟡/🔴 评级并给出通俗解释，启动前用内存估计判断模型能否装下，失败时翻译错误信息。仪表盘可发现终端启动的服务器、显示 GPU 显存与生成速度，支持内置聊天、基准测试与 CSV 导出。README 说明衍生自 vllm-cli。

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

- 对每个设置按实际硬件给出红绿灯评级与内存估计
- 支持 6 种推理引擎并自动检测已安装项
- 仪表盘显示 GPU 显存占用与 prefill/decode 速度
- 可发现外部启动的服务器并提供内置聊天与基准对比

## 适用场景

- 不想记忆命令行参数地运行本地大模型
- 启动前判断模型能否装进自己的显存/内存
- 在同一界面管理多个推理服务器并对比性能

## 场景标签

 · 领域:LLM 基础设施/本地推理

## 证据(README 行号)

> L18: A friendly, browser-based control panel for downloading and running large
> L21: **ExLlamaV3 via TabbyAPI**, **SGLang**, or **Hugging Face TGI**.
> L25: Every setting is rated 🟢 / 🟡 / 🔴 (green / yellow / red) **against your

## 星数曲线

```mermaid
xychart-beta
    title "jimdawdy-hub/Local-LLM-Launcher-GUI 星数(近 3 点)"
    x-axis ["2026-12-12", "2026-12-24", "2026-12-25"]
    y-axis "stars" 50 --> 53
    line [51, 52, 52]
```

2026-12-12 51 → 2026-12-25 52（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-11 · 置信度 mid · 依据 README sha `5c9e00b754ba` · [字段定义](../../DATASET.md)*
