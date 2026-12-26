# huangy7/seshbuddy

⭐ 10 · Rust · MIT · 推送 2026-10-20 · [GitHub](https://github.com/huangy7/seshbuddy) · [官网](https://seshbuddy.huangy.top) · 个人维护

**给 AI 编码 agent 用户的本地会话浏览与流量查看桌面工具**

以桌面应用形式读取 Claude Code、Codex、Gemini、Aider 等多种 CLI 已写入磁盘的会话数据，本地建索引后提供统一树状浏览、书签、归档与全文检索（基于 Tantivy，覆盖 prompt、回复、工具调用与代码块）。附带 seshbuddy 反向代理，可查看请求/响应负载、延迟与 token 用量；内置 Monaco 编辑器与 Git diff 查看改动。桌面助手可对历史会话提问并给出带来源引用的回答。需 Node.js v20+ 与 Rust 工具链从源码构建。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 多 CLI 会话统一浏览、书签与归档（13 个工具）
- 基于 Tantivy 的本地全文索引与统一搜索
- 反向代理查看请求负载、延迟与 token 用量
- 本地运行，无账号无遥测

## 适用场景

- 跨多个 AI 编码 CLI 统一检索和管理历史会话
- 查看 agent 实际发送的 API 请求与 token 消耗
- 用 diff 审查 agent 修改的代码

## 场景标签

`LLM 可观测性` `代码审查` · 领域:编码与开发

## 证据(README 行号)

> L21: SeshBuddy is a native desktop workbench for the sessions you build with AI coding agents. It reads the session data
> L29: |**API Reverse Proxy & Traffic Inspector**|`seshbuddy-proxy` sits between your CLI and the vendor endpoint (**Claud

## 星数曲线

```mermaid
xychart-beta
    title "huangy7/seshbuddy 星数(近 5 点)"
    x-axis ["2026-10-18", "2026-11-01", "2026-11-06", "2026-12-25", "2026-12-26"]
    y-axis "stars" 7 --> 11
    line [8, 9, 8, 10, 10]
```

2026-10-18 8 → 2026-12-26 10（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-24 · 置信度 high · 依据 README sha `9b6ac35988f7` · [字段定义](../../DATASET.md)*
