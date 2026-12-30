# IronAdamant/wikifier

⭐ 14 · Rust · MIT · 推送 2026-12-26 · [GitHub](https://github.com/IronAdamant/wikifier) · [官网](https://github.com/IronAdamant/wikifier) · 个人维护

**为 AI 编码助手维护代码库 wiki、依赖地图与变更日志**

Wikifier 是面向 AI 编码助手的代码库文档与变更追踪系统：维护依赖连线地图、文件级健康矩阵（绿/黄/红状态）与记录每次修改原因的变更日志，助手可通过 MCP 服务器或 JSON CLI 调用 31 个工具（分 6 组）进行查询、记录与校验。本体为单个 Rust 二进制，零第三方依赖；旧 Python/PyPI 版本已冻结不再支持。另带本地静态 HTML 面板供人浏览文件树与健康状态，项目状态通过 Git 跟踪。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 31 个 MCP 工具分 6 组，可按 AGENTS.md 配置启用范围
- 依赖地图与文件健康矩阵：回答“谁依赖此文件”与状态校验
- 变更日志记录每次修改原因，跨会话继承上下文
- 单个 std-only Rust 二进制，零第三方包

## 适用场景

- AI 助手修改共享文件前查询依赖与历史警告
- 新会话冷启动时获取上次工作进度清单
- 代码新增公开函数后强制 wiki 笔记同步更新
- 团队通过 Git 跟踪文档与变更原因

## 场景标签

 · 领域:开发者工具/代码库文档

## 证据(README 行号)

> L16: Wikifier maintains a compact, lightweight codebase wiki built specifically for AI coding assistants to read and upd
> L41: Wikifier (`v5.10.0`) is the **codebase dependency map, per-file wiki health matrix, and semantic change journal** i
> L87: The server speaks newline-delimited JSON-RPC on stdio. With Claude Code:

## 星数曲线

```mermaid
xychart-beta
    title "IronAdamant/wikifier 星数(近 3 点)"
    x-axis ["2026-12-01", "2026-12-05", "2026-12-30"]
    y-axis "stars" 12 --> 15
    line [13, 14, 14]
```

2026-12-01 13 → 2026-12-30 14（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-29 · 置信度 mid · 依据 README sha `452372361d69` · [字段定义](../../DATASET.md)*
