# Vibra-Ingenn/Janus

⭐ 138 · Go · MIT · 推送 2026-12-11 · [GitHub](https://github.com/Vibra-Ingenn/Janus) · [官网](https://adeptuscamini.com/janus.html) · 个人维护

**单文件本地 LLM 运行器：统一管理本地模型并提供 OpenAI 兼容接口**

面向在 PC 上运行本地大模型用户的 Go 单二进制程序：扫描本机已有的 GGUF 模型（Ollama、LM Studio、Hugging Face 缓存等目录），根据显存/内存自动加载适配的模型，内置 llama.cpp（Vulkan 多 GPU、GPU+CPU 分层）作为推理后端，通过浏览器控制台管理模型加载、下载（Hugging Face 搜索）、请求日志与参数设置，并暴露 OpenAI 兼容 API（/v1/chat/completions 等），使任意支持 OpenAI API 的应用接入本地模型。Windows 提供压缩包，Linux/Windows 均可从源码构建（Go 1.25+）；支持本地模型前置、云端服务按名称路由转发及失败回退。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | `cpu-ok` | |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 单二进制、无 Python/Docker 依赖，双击启动浏览器控制台
- 扫描本机 Ollama/LM Studio/Hugging Face 缓存等目录中的 GGUF 模型并按显存自动匹配加载
- 内置 llama.cpp Vulkan 后端，支持多 GPU 显存汇总与 GPU/CPU 层拆分
- 提供 OpenAI 兼容 API 与模型热切换、投机解码等功能

## 适用场景

- 在本机统一管理分散的 GGUF 模型并一键加载/卸载
- 为 Cursor、Cline、Open WebUI 等应用提供统一的本地模型接口
- 通过浏览器控制台搜索并下载 Hugging Face 模型
- 多 GPU 环境下运行超出单卡显存的模型

## 场景标签

`推理引擎` · 领域:训练与推理

## 证据(README 行号)

> L3: # Janus: run local AI models on your PC, managed from one console
> L6: **Janus finds them all, runs the one that fits your graphics card, and gives every app one address to use.**
> L44: - **Finds the models you already have:** Janus's own `models\` folder, LM Studio, Ollama, the Hugging Face cache, a
> L73: |Base URL|`http://127.0.0.1:8990/v1`|

## 星数曲线

```mermaid
xychart-beta
    title "Vibra-Ingenn/Janus 星数(近 4 点)"
    x-axis ["2026-12-13", "2026-12-20", "2026-12-21", "2026-12-26"]
    y-axis "stars" 135 --> 139
    line [136, 137, 138, 138]
```

2026-12-13 136 → 2026-12-26 138（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-12 · 置信度 high · 依据 README sha `9d2c30443cbd` · [字段定义](../../DATASET.md)*
