# akash07k/goldfinch

⭐ 3 · TypeScript · AGPL-3.0 · 推送 2027-01-01 · [GitHub](https://github.com/akash07k/goldfinch) · 个人维护

**面向屏幕阅读器用户的 AI Agent 无障碍桌面界面**

为键盘与屏幕阅读器（NVDA/JAWS/Narrator）用户构建的 AI agent 桌面客户端，内置 Pi agent harness，内置 llama.cpp 模型管理。用户以自然语言描述任务，agent 读取/修改文件并运行命令完成编码、写作、文件整理等；当前仅支持 Pi，其他 agent 在路线图中。后端也可在 Linux 上运行，从浏览器远程连接。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `viral` | AGPL-3.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 内置 Pi agent harness，无需单独安装
- 支持屏幕阅读器朗读与盲文输出，语音进度提示与音效
- 支持多会话并行、分支与导出，键盘快捷键驱动
- 通过 OpenAI 兼容 API 接入本地 llama.cpp/Ollama 模型服务器

## 适用场景

- 视障用户通过键盘和 NVDA 驱动 AI agent 完成编码/写作任务
- 不想使用终端或配套应用的 agent 用户需要桌面图形界面
- 在本地运行 llama.cpp/Ollama 模型并从界面加载/卸载模型
- 从浏览器连接远程 Linux 后端使用 agent

## 场景标签

`AI 助手` · 领域:对话与助手

## 证据(README 行号)

> L5: Goldfinch is a full-featured, accessibility-focused desktop interface for AI
> L92: packages. Pi does the agent's work, and Goldfinch is how you drive it.
> L260: Accessibility is the starting point of Goldfinch, not something extra or an

## 星数曲线

```mermaid
xychart-beta
    title "akash07k/goldfinch 星数(近 2 点)"
    x-axis ["2026-12-31", "2027-01-02"]
    y-axis "stars" 2 --> 4
    line [3, 3]
```

2026-12-31 3 → 2027-01-02 3（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-31 · 置信度 mid · 依据 README sha `1a4645060370` · [字段定义](../../DATASET.md)*
