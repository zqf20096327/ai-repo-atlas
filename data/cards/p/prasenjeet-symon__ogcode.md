# prasenjeet-symon/ogcode

⭐ 150 · C · AGPL-3.0 · 推送 2026-12-27 · [GitHub](https://github.com/prasenjeet-symon/ogcode) · [官网](https://ogcode.in) · 个人维护

**本地优先的开源编码 agent：把意图变成完成的代码工作**

Ogcode 是用 Go 编写的开源编码 agent，以单个二进制运行于本机，通过浏览器（localhost:9595）或桌面窗口使用。它编辑真实仓库（以 git diff 呈现改动）、运行构建测试与 lint、读取 PDF/Word/Excel、通过内置 Browser 面板与 Ogweb 扩展操作 Chrome、借助 ffmpeg 处理音视频，并支持 Markdown skills 与 MCP 工具接入。核心机制包括 agentic loop memory（按轮次召回短笔记而非重发全部上下文）、代码库索引地图（ogcode index 定位到具体行）、Ask/Auto/Yolo 三级权限模式。模型 key 自备；默认上报使用事件，AGPL-3.0 许可，闭源嵌入需商业许可。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `dual` | AGPL-3.0 |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- agentic loop memory：按轮次召回笔记，长会话 token 消耗保持平稳
- 代码库索引地图，逐文件夹定位到具体文件与行
- Ask/Auto/Yolo 三级权限模式，支持 deny 规则
- 支持 Anthropic/OpenAI/xAI/OpenRouter 及本地 Ollama 等模型

## 适用场景

- 让 agent 在真实仓库中修复失败的测试并审查 git diff
-  monorepo 中快速定位并修改具体代码
- 通过浏览器操作扩展实现网页自动化任务
- 本地或服务器自托管的多模型编码助手

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L7: **Ogcode is an open-source coding agent powered by agentic loop memory.** It runs on your machine, opens in your bro
> L82: One Go binary with a web UI and no account. Keep it local, or host it behind a login.

## 星数曲线

```mermaid
xychart-beta
    title "prasenjeet-symon/ogcode 星数(近 4 点)"
    x-axis ["2026-12-04", "2026-12-18", "2026-12-24", "2027-01-02"]
    y-axis "stars" 147 --> 151
    line [148, 149, 150, 150]
```

2026-12-04 148 → 2027-01-02 150（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-28 · 置信度 high · 依据 README sha `35f94cef0eb6` · [字段定义](../../DATASET.md)*
