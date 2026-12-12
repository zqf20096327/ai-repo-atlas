# user01234-sl/Llama-UI-Python

⭐ 8 · Python · NOASSERTION · 推送 2026-12-08 · [GitHub](https://github.com/user01234-sl/Llama-UI-Python) · 个人维护

**面向 Termux/Android 的 llama.cpp 终端聊天前端**

用 Rich 与 prompt-toolkit 构建的 Python 终端界面，本身不包含或编译 llama.cpp，而是管理外部 llama-server 进程并与之通信。功能包括首次启动配置向导、GGUF 模型管理与按模型保存的配置档案（启动参数、温度、top_p/top_k、系统提示词）、流式响应与思考面板分离显示、聊天附件（txt/md 及视觉模型图片）、会话保存与历史管理、Hugging Face GGUF 下载。安装依赖 Python 3.9+，专为 Termux on Android 设计。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 管理 llama-server 子进程的启动/停止/日志查看与按模型切换
- 按 GGUF 路径保存每模型配置档案（启动 flags、采样参数、系统提示词）
- 思考内容与回答分面板显示（支持 reasoning_content 与 <think> 标签）
- 支持本地导入与从 Hugging Face 按 repo ID+文件名下载 GGUF

## 适用场景

- 在 Android/Termux 上通过终端与本地 GGUF 模型对话
- 统一管理多个模型的 llama-server 启动参数与生成设置
- 在低带宽环境下下载并运行本地模型，注意数 GB 的存储占用

## 场景标签

`聊天机器人` · 领域:对话与助手

## 证据(README 行号)

> L3: A Python package providing a friendly Rich-powered terminal frontend for `llama.cpp`, designed with Termux on Androi
> L39: Llama-UI does not include or compile llama.cpp. You need a working `llama-server` installation.
> L46: - A working `llama.cpp` build that provides `llama-server`

## 星数曲线

```mermaid
xychart-beta
    title "user01234-sl/Llama-UI-Python 星数(近 4 点)"
    x-axis ["2026-12-03", "2026-12-04", "2026-12-09", "2026-12-12"]
    y-axis "stars" 2 --> 9
    line [3, 7, 8, 8]
```

2026-12-03 3 → 2026-12-12 8（+5）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-03 · 置信度 high · 依据 README sha `a1cb1aaeef02` · [字段定义](../../DATASET.md)*
