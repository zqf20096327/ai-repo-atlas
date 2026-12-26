# nri99/ruvo

⭐ 4 · JavaScript · MIT · 推送 2026-12-25 · [GitHub](https://github.com/nri99/ruvo) · 个人维护

**本地运行的浏览器 AI agent：代替用户上网操作并在付款/预订前确认**

在本地 PC 运行的开源 AI agent，用自己的浏览器访问真实网站：搜索、比价、填表、读取页面，发送邮件、付款、预订和提交表单前会暂停等待用户确认，该门控由代码而非模型强制执行。运行 GGUF 本地模型（通过 llama.cpp），云模型默认关闭需逐个授权；答案会对照实际读取的页面核验，失败任务转为教训进入回归测试。附带 Ruvo Coder 编程 agent（终端 asc 或 Web UI）与命令风险门控，可作为 Claude Code/Codex 的插件 hook 使用。需 Windows 或 Linux，8 GB 显卡即可。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 危险操作需用户批准，由代码强制而非模型约束，防提示注入
- 本地优先：GGUF 模型经 llama.cpp 运行，服务器仅监听 127.0.0.1
- 约 65 个工具统一供 Web UI、CLI 与 agent 使用，含 MCP 双向接入
- 发布门控回归：行为修复转为评分教训，autopilot 空闲时测试

## 适用场景

- 让 agent 代为完成购物、比价、旅行预订等网页操作
- 本地模型做带引用来源的研究报告
- 在本地 GPU 上用编程 agent 修 bug 并自动跑测试
- 为 Claude Code/Codex 增加破坏性命令拦截 hook

## 场景标签

`浏览器自动化` `编码 Agent` `AI 助手` · 领域:效率与自动化

## 证据(README 行号)

> L5: ### A free, open-source AI agent that uses the web for you, running on your own PC.
> L34: - **Uses real websites.** It searches, compares, fills in forms and reads pages in its own browser, while you watch
> L82: - **Local first.** It runs on a consumer GPU with GGUF models (Qwen 9B and Qwen MoE) through

## 星数曲线

```mermaid
xychart-beta
    title "nri99/ruvo 星数(近 3 点)"
    x-axis ["2026-12-24", "2026-12-25", "2026-12-26"]
    y-axis "stars" 2 --> 5
    line [3, 4, 4]
```

2026-12-24 3 → 2026-12-26 4（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-24 · 置信度 mid · 依据 README sha `82cd4fbdb366` · [字段定义](../../DATASET.md)*
