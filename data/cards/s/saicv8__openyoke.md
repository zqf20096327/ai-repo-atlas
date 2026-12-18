# saicv8/openyoke

⭐ 10 · Rust · MIT · 推送 2026-12-17 · [GitHub](https://github.com/saicv8/openyoke) · 个人维护

**基于 Ollama 的本地桌面聊天应用，对话以树状图分支管理**

用 Tauri（Rust 后端 + 原生 Web UI）构建的 Ollama 桌面图形界面：对话组织为节点树，每个节点存一问一答，分支时模型只读取根到当前节点的路径，兄弟分支上下文互不干扰；内置模型库浏览、下载进度与删除管理，流式输出，数据以 JSON 存于用户指定文件夹。也可填入 API key 使用 Claude、GPT、Gemini 等云模型；带可选的 DuckDuckGo 网络搜索注入。运行依赖本机已安装并启动的 Ollama。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 对话树形分支：从任意节点开新方向，分支间上下文隔离（Rust 后端强制）
- 应用内模型管理：浏览/搜索/按进度下载/删除 Ollama 模型，无需终端
- 本地 Ollama 与自备 API key 的云模型（Anthropic/OpenAI 兼容/Gemini）可在同一 UI 中混用
- 可选网络搜索：搜索并连同来源注入提示词，适用于包括本地模型在内的任意模型

## 适用场景

- 本地离线运行开源模型进行私密对话
- 对同一问题并行探索多个回答方向并保持各分支独立
- 不想用命令行管理本地大模型的用户
- 让本地离线模型借助网络搜索回答时效性问题

## 场景标签

`聊天机器人` · 领域:对话与助手

## 证据(README 行号)

> L7: OpenYoke is an open-source **Ollama desktop GUI** and **private ChatGPT alternative**. Run open models locally via O
> L24: - 🌳 **Branching conversations, not a linear log.** Every exchange is a node in a tree. Ask a follow-up, or branch o

## 星数曲线

```mermaid
xychart-beta
    title "saicv8/openyoke 星数(近 2 点)"
    x-axis ["2026-12-12", "2026-12-18"]
    y-axis "stars" 9 --> 11
    line [10, 10]
```

2026-12-12 10 → 2026-12-18 10（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-11 · 置信度 high · 依据 README sha `73626bb9ccc7` · [字段定义](../../DATASET.md)*
