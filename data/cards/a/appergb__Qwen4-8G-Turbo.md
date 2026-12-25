# appergb/Qwen4-8G-Turbo

⭐ 100 · Python · NOASSERTION · 推送 2026-12-23 · [GitHub](https://github.com/appergb/Qwen4-8G-Turbo) · [官网](https://drive.google.com/drive/folders/1bb7ycUwhioXovh3XWQbGbYdIGDiNJ3cL) · 个人维护 · 中文 README

**让 8GB 显存 Windows 笔记本本地运行 Qwen 35B 的推理引擎**

面向 Windows 10/11 + NVIDIA GPU 的本地 LLM 推理引擎，通过 OpenAI 兼容服务端（serve.py）提供 /v1/chat/completions 接口，运行 Qwen4-35B-A3B 无审查版模型。README 声称 8GB 显存可用、峰值 186.67 tok/s、1M 上下文与 Agent 前缀缓存机制；提供免装 Python/CUDA 的离线便携包，源码含 C++/CUDA 补丁与 39 项测试。路线图显示 Linux/Docker 支持尚在规划中，当前仅覆盖 Windows。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | `gpu-8g` | |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | `idea` | |

## 能力要点

- 提供 OpenAI 兼容接口（127.0.0.1:8051/v1），可接入 Cline、Continue、Cherry Studio 等客户端
- Agent 前缀缓存：README 记载 99.80% 命中率，多轮历史热恢复 192.4 ms
- 零依赖绿色便携包：内置 Python 运行时，免配 CUDA 环境，支持 28 MB 增量热更新
- 原生多模态支持：图片、PDF、视频内容解析，含历史图降采样方案

## 适用场景

- 在 8GB 显存笔记本上本地运行 35B 参数模型进行推理
- 为本地代码 Agent 工具提供 OpenAI 兼容的推理后端
- 处理超长上下文文档（README 称支持 1,048,576 窗口）
- 需要数据完全留存在本地、断网可用的推理部署

## 场景标签

`推理引擎` `模型网关` · 领域:Agent 开发

## 证据(README 行号)

> L92:     A["客户端 / AI Agent<br/>Cline · Roo Code · OpenCode<br/>Continue · Cherry Studio"] -->|"OpenAI 兼容 API<br/>/v1/cha
> L130: 服务启动后默认提供标准 OpenAI 兼容接口（`http://127.0.0.1:8051/v1`），模型名称填写 **`Qwen4-35B-A3B`**：
> L42: > - **完整源码现已合入本仓库**：包含 OpenAI 兼容服务端（`serve.py` / `qwen_local/`）、本地运维脚手架（`local.py` / `desktop.py`）、完整 C++/CUDA 引擎补丁

## 星数曲线

```mermaid
xychart-beta
    title "appergb/Qwen4-8G-Turbo 星数(近 7 点)"
    x-axis ["2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-25"]
    y-axis "stars" 0 --> 109
    line [9, 19, 20, 32, 89, 97, 100]
```

2026-12-18 9 → 2026-12-25 100（+91）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-24 · 置信度 mid · 依据 README sha `7fb0df64173a` · [字段定义](../../DATASET.md)*
