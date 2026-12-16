# AbuZar-Ansarii/Android-GPU

⭐ 38 · HTML · MIT · 推送 2026-11-03 · [GitHub](https://github.com/AbuZar-Ansarii/Android-GPU) · 个人维护

**把 Android 手机变成 PC 的离线本地 LLM 推理加速器**

通过 Termux 脚本在 Android 手机上编译并运行 llama.cpp，将 LLM 推理算力放到手机端执行：提供一键脚本（克隆仓库、编译 llama.cpp、下载 135M–3B 模型、启动 8080 端口的 Web UI 与 API 服务）和手动 adb 推送两种部署方式。支持 Vulkan 移动 GPU 卸载、ARM Dot Product 指令、大核绑核、Flash Attention 等加速选项，通过 USB (ADB) 或局域网 Wi-Fi 从 PC 访问。按手机 RAM 分档推荐量化模型，内置多模态视觉支持与 OpenAI 兼容 API。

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

- 一键 Termux 脚本完成克隆、编译 llama.cpp、下载模型并启动 8080 端口服务
- 支持 Vulkan 移动 GPU 卸载、ARM Dot Product 指令与大核绑核等加速机制
- USB (ADB) 隧道与局域网 Wi-Fi 两种 PC 连接方式
- 提供 OpenAI 兼容 API 与 Ollama 格式端点，适配 VS Code 插件与手机端应用

## 适用场景

- 让无独显的旧笔记本通过手机运行本地 LLM
- 为 VS Code 的 Continue/Cline 等插件提供本地推理端点
- 在无网络环境下用手机浏览器直接对话本地模型
- 给 AutoDroid 等手机自动化 Agent 提供 Ollama 格式接口

## 场景标签

`推理引擎` · 领域:训练与推理

## 证据(README 行号)

> L8: **Offload local LLM compute, neural execution, and RAM allocation directly to your Android smartphone over high-spee
> L25: > 3. Installs compilers and builds `llama.cpp` using all phone CPU cores.
> L27: > 5. Launches the Web UI and OpenAI API server at `http://localhost:8080`.

## 星数曲线

```mermaid
xychart-beta
    title "AbuZar-Ansarii/Android-GPU 星数(近 10 点)"
    x-axis ["2026-11-17", "2026-11-18", "2026-11-20", "2026-11-26", "2026-11-29", "2026-12-02", "2026-12-03", "2026-12-10", "2026-12-12", "2026-12-16"]
    y-axis "stars" 29 --> 39
    line [30, 31, 32, 33, 34, 35, 36, 37, 38, 38]
```

2026-11-17 30 → 2026-12-16 38（+8）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-08 · 置信度 high · 依据 README sha `8675363e69e2` · [字段定义](../../DATASET.md)*
