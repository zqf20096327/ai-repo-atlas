# lhz56/bento

⭐ 389 · JavaScript · MIT · 推送 2026-12-27 · [GitHub](https://github.com/lhz56/bento) · [官网](https://takeitapart.app) · 个人维护

**面向学习者的代码拆解应用：粘贴 GitHub 仓库生成可运行课程**

开源桌面应用（Electron）与网页版：用户提问后由本机已登录的 AI CLI 生成课程，代码在沙盒中运行并逐行解释。支持粘贴 GitHub 链接生成项目蓝图、走查 pull request、审查本地 Git 改动（部分功能可离线）。不使用 API key 与账号，直接调用用户已有订阅的 Claude/ChatGPT/Gemini/Copilot CLI，或指向 Ollama 等本地模型。提供 MCP 地址供 ChatGPT/Claude 等接入查询公开仓库。Mac 安装包已签名公证，Windows/Linux 为早期构建。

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

- 问题生成可运行课程：代码运行、动态图示、逐行英文解释
- 拆解 30 个知名项目并核对真实文件路径，附 34 个算法谜题
- Explain my changes 本地 Git 改动审查，可离线运行
- 通过 MCP 地址接入 ChatGPT/Claude/Claude Code/Codex/Cursor 查询公开仓库

## 适用场景

- 学习真实开源项目（React、SQLite、Redis 等）的内部结构
- 让 AI 把算法问题变成可运行、可视化的课程
- 审查 agent 或同事提交的代码改动并预测行为
- 无需 API key，用已有 AI 订阅驱动代码学习

## 场景标签

`教程课程` `代码审查` `AI 助手` · 领域:编码与开发

## 证据(README 行号)

> L39:  A question typed into Bento becomes a lesson that writes itself, runs its code, and explains every line in plain E
> L51:  How it works: you ask, the AI already signed in on your Mac writes a lesson, Bento runs it in a sandbox. All on yo

## 星数曲线

```mermaid
xychart-beta
    title "lhz56/bento 星数(近 24 点)"
    x-axis ["2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-23", "2026-12-24", "2026-12-26", "2026-12-27"]
    y-axis "stars" 0 --> 427
    line [7, 11, 15, 17, 19, 23, 26, 28, 206, 328, 340, 345, 347, 359, 371, 373, 379, 381, 384, 385, 386, 388, 389, 389]
```

2026-11-29 7 → 2026-12-27 389（+382）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-24 · 置信度 high · 依据 README sha `a1a009bbaf06` · [字段定义](../../DATASET.md)*
