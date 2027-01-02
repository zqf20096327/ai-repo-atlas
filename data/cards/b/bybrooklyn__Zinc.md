# bybrooklyn/Zinc

⭐ 43 · Zig · Apache-2.0 · 推送 2027-01-01 · [GitHub](https://github.com/bybrooklyn/Zinc) · 个人维护

**在 8 GB 显卡的个人电脑上本地运行 35B 模型的推理内核**

用 Zig 与 C 编写的本地推理内核，在配备 8 GB 显存的消费级显卡上运行 Qwen4-35B-A3B（MoE：注意力/共享部分放显卡，专家放 CPU，22 GB 表从 SSD 读取）。提供浏览器聊天页、终端聊天、OpenAI/Anthropic/Responses 兼容 API，以及读取、搜索、编辑文件并运行命令的编码代理 zinc。通过安装脚本部署，也可从源码构建；README 未声明 Windows CUDA 后端已验证。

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

- 8 GB 显存运行 35B MoE 模型，README 给出 RTX 3070 Ti 上的吞吐数据
- 编码代理 zinc：文件读写、沙箱执行、/undo、计划模式、子代理与后台命令
- 提供 OpenAI、Anthropic 和 Responses 兼容 API，支持图像、工具调用与 JSON 输出
- 支持 CUDA、Vulkan、HIP、Metal 后端与推测解码、内置量化器

## 适用场景

- 在本地游戏 PC 上私有运行大模型进行聊天与代码生成
- 用自己的模型驱动 Claude Code 类编码工作流
- 为其他程序提供本地 OpenAI 兼容推理 API

## 场景标签

`模型网关` `编码 Agent` · 领域:Agent 开发

## 证据(README 行号)

> L9: Zinc runs Qwen4-35B-A3B on a gaming PC with an 8 GB graphics card. It comes with a coding agent, a chat page, a chat
> L44: zn serve      # the chat page and the APIs, at http://127.0.0.1:8080
> L94: - OpenAI, Anthropic and Responses APIs, with images, tool calls and JSON output.

## 星数曲线

```mermaid
xychart-beta
    title "bybrooklyn/Zinc 星数(近 4 点)"
    x-axis ["2026-12-30", "2026-12-31", "2027-01-01", "2027-01-02"]
    y-axis "stars" 39 --> 44
    line [40, 41, 43, 43]
```

2026-12-30 40 → 2027-01-02 43（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-30 · 置信度 high · 依据 README sha `3d6d031c62d2` · [字段定义](../../DATASET.md)*
