# wici-ai/inferssd

⭐ 1,079 · C++ · Apache-2.0 · 推送 2026-12-24 · [GitHub](https://github.com/wici-ai/inferssd) · [官网](https://wici.ai/wici-infer) · 组织维护 · 中文 README

**从 SSD 流式加载 MoE 专家，本地运行超出内存/显存的大模型**

基于 llama.cpp 的推理引擎，通过从 SSD 流式读取 MoE 专家权重，运行总参数量超出本机 RAM/VRAM 的模型；读取标准 GGUF 文件，提供浏览器聊天界面与 OpenAI 兼容 API。提供 macOS/Windows 桌面应用（WiCi Infer）与命令行安装脚本；Linux 从源码构建需 Git、Python 3.9+、C/C++ 编译器、systemd cgroup v2 及 CUDA/ROCm 工具包；NVIDIA GPU 的 Linux 环境可直接使用发布版 Docker 镜像。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `None` |  |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 基于 llama.cpp 从 SSD 流式加载 MoE 专家权重
- 使用标准 GGUF 文件，提供浏览器聊天与 OpenAI 兼容 API
- 提供免终端的 macOS/Windows 桌面应用 WiCi Infer
- Linux 提供 Docker 镜像，免构建运行

## 适用场景

- 在内存不足的机器上本地运行大型 MoE 模型
- 搭建本地 OpenAI 兼容 API 供其他客户端调用
- 通过浏览器界面进行本地模型聊天

## 场景标签

`推理引擎` · 领域:训练与推理

## 证据(README 行号)

> L17: **Run models larger than your RAM or VRAM.** InferSSD builds on llama.cpp to run large mixture-of-experts (MoE) mod
> L69: # Or start the web UI and an OpenAI-compatible API at http://127.0.0.1:8080
> L61: On macOS 15 or later on Apple silicon and on Windows 10 or 11 x64, the installer downloads the release's prebuilt m

## 星数曲线

```mermaid
xychart-beta
    title "wici-ai/inferssd 星数(近 27 点)"
    x-axis ["2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25"]
    y-axis "stars" 1057 --> 1328
    line [1306, 1163, 1169, 1179, 1197, 1241, 1187, 1205, 1210, 1212, 1216, 1223, 1233, 1238, 1219, 1224, 1239, 1179, 1181, 1186, 1189, 1173, 1174, 1175, 1179, 1187, 1079]
```

2026-11-26 1,306 → 2026-12-25 1,079（-227）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-24 · 置信度 high · 依据 README sha `97dced365523` · [字段定义](../../DATASET.md)*
