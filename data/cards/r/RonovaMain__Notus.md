# RonovaMain/Notus

⭐ 3 · Python · GPL-3.0 · 推送 2026-12-04 · [GitHub](https://github.com/RonovaMain/Notus) · 个人维护

**面向老旧硬件的离线 GGUF 本地大模型聊天界面**

基于 PyQt6 的图形界面，封装 llama.cpp 的 llama-server 后端，用于在本地离线运行 GGUF 格式语言模型。内置 CI 编译的 Vulkan 后端构建，CPU 指令集仅要求 AVX1，可运行于不支持 AVX2 的老处理器及 NVIDIA/AMD/Intel 各家显卡。提供拖拽加载模型、一键切换与内存卸载、按模型生成参数配置、VRAM/RAM 指示与自动 GPU 层数计算、预设方案、Markdown 流式聊天；无遥测，服务端仅监听 127.0.0.1。Windows/Linux 提供安装包，Linux 版仅支持 CPU。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `viral` | GPL-3.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 无需 AVX2，兼容 AMD FX、Sandy/Ivy Bridge 等老 CPU
- Vulkan 统一后端支持 NVIDIA/AMD/Intel 显卡
- VRAM/RAM 指示与自动 GPU 层分配，显存不足自动降层重试
- 内置模型卸载与空闲自动卸载以释放内存

## 适用场景

- 在没有 AVX2 的旧电脑上本地跑 GGUF 模型
- 离线私有环境下的本地聊天，无遥测
- 在显存有限的显卡上自动分配模型层运行

## 场景标签

`聊天机器人` `推理引擎` · 领域:对话与助手

## 证据(README 行号)

> L9: Notus представляет собой графический интерфейс на PyQt6 для `llama-server` из проекта llama.cpp. Встроенные сборки к
> L7: Работает на процессорах **без поддержки AVX2** (AMD FX, Sandy/Ivy Bridge…) и на **видеокартах различных производител

## 星数曲线

```mermaid
xychart-beta
    title "RonovaMain/Notus 星数(近 2 点)"
    x-axis ["2026-11-29", "2026-12-07"]
    y-axis "stars" 2 --> 4
    line [3, 3]
```

2026-11-29 3 → 2026-12-07 3（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-29 · 置信度 high · 依据 README sha `4104c69299c2` · [字段定义](../../DATASET.md)*
