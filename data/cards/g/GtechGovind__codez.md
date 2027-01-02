# GtechGovind/codez

⭐ 6 · Rust · MIT · 推送 2026-12-31 · [GitHub](https://github.com/GtechGovind/codez) · [官网](https://gtechgovind.github.io/codez/) · 个人维护

**开源 Rust 桌面端编码 Agent，自选模型自主改码跑测试**

以纯 Rust 与 GPUI 渲染的原生桌面编码 Agent：描述任务后自主探索代码、写改动、运行构建与测试并修复错误，每条命令在旁侧终端实时流式显示。支持任意模型提供商并可在会话中切换，最多 6 个子 Agent 并行，项目索引用 SQLite+BM25 无 AI 建图，系统提示与工具 schema 固定约 2,102 tokens，利用提示缓存降低成本。MIT 许可，无需账号，密钥存本地凭据库。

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

- 多子 Agent 并行（最多 6 个 subchat、4 路读取）与后台 dev server 管理
- 任意模型接入，可中途切换；支持 Ollama 本地模型不外传代码
- SQLite+BM25 项目符号索引，无需 AI 即可一次定位代码
- 固定上下文开销约 2,102 tokens，命令输出截断至 16 KB 送入模型

## 适用场景

- 让 Agent 自主完成改代码、跑测试、修报错的完整任务
- 在本地模型上离线处理私有代码库
- 同一任务中按步骤混用不同价位的模型控制成本

## 场景标签

`编码 Agent` `多智能体` · 领域:Agent 开发

## 证据(README 行号)

> L3: ### The open source AI coding agent, as a fast native desktop app.
> L23: **Describe the task. Watch it ship.** Codez explores your code, writes the change, runs your build and your tests, 
> L34: |**🔓 Every model, no lock-in**|Anthropic, OpenAI, Gemini, Groq, xAI, DeepSeek, OpenRouter, Ollama or your own serve

## 星数曲线

```mermaid
xychart-beta
    title "GtechGovind/codez 星数(近 5 点)"
    x-axis ["2026-12-21", "2026-12-22", "2026-12-27", "2027-01-01", "2027-01-02"]
    y-axis "stars" 2 --> 7
    line [3, 4, 5, 6, 6]
```

2026-12-21 3 → 2027-01-02 6（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-20 · 置信度 high · 依据 README sha `37d48912f0ee` · [字段定义](../../DATASET.md)*
