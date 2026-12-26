# appergb/MoE-Turbo

⭐ 103 · Python · NOASSERTION · 推送 2026-12-25 · [GitHub](https://github.com/appergb/MoE-Turbo) · [官网](https://drive.google.com/drive/folders/1bb7ycUwhioXovh3XWQbGbYdIGDiNJ3cL) · 个人维护 · 中文 README

**8GB 显存笔记本上本地运行 35B 模型的推理引擎**

面向 Windows + NVIDIA 8GB 显存设备的本地大模型推理引擎，运行 Qwen4-35B-A3B 无审查量化模型，提供 OpenAI 兼容 HTTP 接口（默认 127.0.0.1:8051/v1）。核心机制包括 DDR5/GPU 混合镜像的显存调度、1M 上下文的 q8_0 KV 管理、多轮 Agent 前缀缓存与多模态历史降采样。分发形式为零依赖离线便携包（内置 Python 运行时），v1.1.1 起源码合入仓库并附带 C++/CUDA 补丁与 39 项单元测试；目前仅支持 Windows，Linux/Docker 尚在规划。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | `gpu-8g` | |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- OpenAI 兼容接口 /v1/chat/completions，可接入 Cline、Roo Code、Continue 等客户端
- Agent 前缀缓存：复用前缀计算状态，README 标注 99.80% 命中率
- 1,048,576 上下文窗口，混合 DDR5 内存镜像承载冷专家权重
- 原生多模态输入：图片、PDF、视频理解与视觉缓存

## 适用场景

- 在 8GB 显存游戏本上离线运行 35B 级别模型
- 为本地 AI 编程工具（Cline/Cursor 等）提供 OpenAI 兼容后端
- 多轮长上下文对话与 Agent 工具调用场景
- 断网环境下保留代码与对话数据的本地推理

## 场景标签

`推理引擎` · 领域:训练与推理

## 证据(README 行号)

> L92:     A["客户端 / AI Agent<br/>Cline · Roo Code · OpenCode<br/>Continue · Cherry Studio"] -->|"OpenAI 兼容 API<br/>/v1/cha
> L130: 服务启动后默认提供标准 OpenAI 兼容接口（`http://127.0.0.1:8051/v1`），模型名称填写 **`Qwen4-35B-A3B`**：


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 mid · 依据 README sha `981998a4d981` · [字段定义](../../DATASET.md)*
