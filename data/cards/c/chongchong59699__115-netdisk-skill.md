# chongchong59699/115-netdisk-skill

⭐ 33 · Python · 推送 2026-12-17 · [GitHub](https://github.com/chongchong59699/115-netdisk-skill) · 个人维护 · 中文 README

**给 Codex/OpenClaw 等 AI agent 的 115 网盘操作 skill**

以 SKILL.md 形式组织的 agent 技能仓库，安装后为 AI agent 提供 115 网盘的扫码登录、cookies 保存与验证、目录浏览、文件搜索、离线下载任务添加与状态查询能力。安装器仅依赖 Python 标准库，会在 skills 目录创建私有 .venv 并安装锁定版本的 p115client；扫码登录输出多种二维码标记（JSON/PNG/file URI/远程 URL/Markdown），兼容 Codex、OpenClaw、Hermes 及纯 CLI agent 监听 stdout 展示。115 网盘操作能力基于 p115client 库实现。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `none` | — |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 115 App 扫码登录并输出 5 种二维码标记，兼容多类 agent
- 目录浏览、文件搜索、离线下载任务添加与状态查询
- 安装器自动创建私有 .venv 并锁定 Python 3.12 与全部依赖版本
- 提供 GitHub Releases 独立二进制作为免 Python 备用方案

## 适用场景

- 让 AI agent 代为浏览和搜索 115 网盘文件
- 通过对话添加磁力链离线下载任务并查询进度
- 在 Codex/OpenClaw 等环境中复用统一的网盘 skill

## 场景标签

`Agent 框架` · 领域:Agent 开发

## 证据(README 行号)

> L3: 给 Codex / AI agent 使用的 115 网盘 skill，支持 115 App 扫码登录、cookies 保存与验证、目录浏览、文件搜索、添加离线下载任务和查看任务状态。
> L85: 扫码登录需要兼容 Codex、OpenClaw、Hermes 和普通 CLI 类 agent。脚本和 release 二进制会同时输出这些二维码标记，agent 应监听 stdout 并选择自己支持的方式展示给用户：

## 星数曲线

```mermaid
xychart-beta
    title "chongchong59699/115-netdisk-skill 星数(近 4 点)"
    x-axis ["2026-12-09", "2026-12-25", "2026-12-28", "2026-12-31"]
    y-axis "stars" 30 --> 34
    line [31, 32, 33, 33]
```

2026-12-09 31 → 2026-12-31 33（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-08 · 置信度 mid · 依据 README sha `96fb7ce0628b` · [字段定义](../../DATASET.md)*
