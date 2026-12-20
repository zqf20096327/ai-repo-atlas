# appergb/Qwen4-8G-Turbo

⭐ 20 · Python · NOASSERTION · 推送 2026-12-19 · [GitHub](https://github.com/appergb/Qwen4-8G-Turbo) · [官网](https://drive.google.com/drive/folders/1bb7ycUwhioXovh3XWQbGbYdIGDiNJ3cL) · 个人维护 · 中文 README

**面向 8GB 显存 Windows 用户的 Qwen 35B 本地推理引擎**

一个在 Windows 上本地运行 Qwen4-35B-A3B（无审查版）的推理引擎发行：提供零依赖便携包（内置 Python 运行时），启动后暴露 OpenAI 兼容接口 /v1/chat/completions，支持 1M 上下文、前缀缓存、图文/PDF 多模态输入。通过 Hugging Face、夸克网盘、Google Drive 分发，支持脚本增量升级；v1.1.1 起合入服务端与 C++/CUDA 补丁源码。README 称路线图规划 Linux/Docker 与跨平台支持。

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

- 提供 OpenAI 兼容 API（127.0.0.1:8051/v1），模型名 Qwen4-35B-A3B
- 零依赖便携包，内置 Python 运行时，免装 CUDA 环境
- 支持 1,048,576 上下文窗口与前缀缓存（README 声称 99.80% 命中率）
- 支持图片、PDF、视频输入的多模态解析

## 适用场景

- 在 8GB 显存 Windows 笔记本上本地运行 35B 级模型
- 为 Cline、Roo Code 等编程 Agent 提供本地推理后端
- 在 Cherry Studio、Chatbox 等客户端中接入本地模型
- 断网环境下本地处理代码与对话数据

## 场景标签

`推理引擎` · 领域:训练与推理

## 证据(README 行号)

> L96:     A["客户端 / AI Agent<br/>Cline · Roo Code · OpenCode<br/>Continue · Cherry Studio"] -->|"OpenAI 兼容 API<br/>/v1/cha
> L145: 服务启动后默认提供标准 OpenAI 兼容接口（`http://127.0.0.1:8051/v1`），模型名称填写 **`Qwen4-35B-A3B`**：
> L101: - **🔥 8G 显存极限压榨**：专为消费级 8GB 显卡深度调优，无需高端工作站即可稳跑 35B 旗舰级模型，显存占用精准锁控、高负载运行依然冷静静音。

## 星数曲线

```mermaid
xychart-beta
    title "appergb/Qwen4-8G-Turbo 星数(近 3 点)"
    x-axis ["2026-12-18", "2026-12-19", "2026-12-20"]
    y-axis "stars" 8 --> 21
    line [9, 19, 20]
```

2026-12-18 9 → 2026-12-20 20（+11）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 high · 依据 README sha `28fc8aa68193` · [字段定义](../../DATASET.md)*
