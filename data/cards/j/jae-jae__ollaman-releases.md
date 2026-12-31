# jae-jae/ollaman-releases

⭐ 33 · 推送 2026-12-15 · [GitHub](https://github.com/jae-jae/ollaman-releases) · [官网](https://ollaman.com) · 个人维护 · 中文 README

**Ollama 的原生桌面工作台：管理本地模型、VRAM 与聊天**

基于 Tauri 和 Rust 构建的 Ollama 桌面客户端，提供本地 Ollama 生命周期管理（自动检测 Ollama.app/Homebrew/systemd/CLI 安装方式并启停）、VRAM 与 GPU/CPU offload 实时遥测、带文件夹与全文搜索的聊天界面、内置网页搜索与 Tavily/SearXNG 搜索选项、Agent 模式（工具调用、文件读写、人工审批）、Hugging Face GGUF 模型发现与本地导入，以及可视化 Modelfile 编辑器。提供 macOS/Windows/Linux 安装包，数据本地存储。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `none` | — |
| 部署形态 | `None` |  |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 一键管理本地 Ollama 生命周期与 VRAM/资源实时遥测
- Agent 模式支持本地模型读写文件、运行 shell 命令，带人工审批与命令黑名单
- Hugging Face GGUF 发现、能力过滤与本地 .gguf 导入
- 可视化模型工厂无需手写 Modelfile 即可调参发布自定义模型

## 适用场景

- 在图形界面中启停、监控和清理本地 Ollama 模型
- 通过本地模型聊天并接入网页搜索或工具型 Agent
- 浏览和下载 Ollama 官方库与 Hugging Face GGUF 模型
- 可视化创建带自定义系统提示词与采样参数的模型

## 场景标签

`聊天机器人` `AI 助手` · 领域:对话与助手

## 证据(README 行号)

> L5:  The native desktop workspace for Ollama.
> L20: Monitor and operate your local Ollama environment without touching a terminal.
> L37: - **Agent Mode & Skills**: Enable tool-using workflows so local models can read/edit files and run shell commands w

## 星数曲线

```mermaid
xychart-beta
    title "jae-jae/ollaman-releases 星数(近 5 点)"
    x-axis ["2026-12-16", "2026-12-19", "2026-12-24", "2026-12-30", "2026-12-31"]
    y-axis "stars" 29 --> 34
    line [30, 31, 32, 33, 33]
```

2026-12-16 30 → 2026-12-31 33（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-16 · 置信度 high · 依据 README sha `28bb969c2e7f` · [字段定义](../../DATASET.md)*
