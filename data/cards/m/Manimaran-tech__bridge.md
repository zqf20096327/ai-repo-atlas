# Manimaran-tech/bridge

⭐ 98 · JavaScript · MIT · 推送 2026-12-01 · [GitHub](https://github.com/Manimaran-tech/bridge) · [官网](https://www.npmjs.com/package/@markmayandi/bridge) · 个人维护 · 中文 README

**把本地代码目录通过 MCP 隧道安全接入网页版 AI 编码客户端的工具**

一个 Node.js CLI 守护进程：在本地为选定的项目文件夹启动 MCP 服务器，自动创建 Cloudflare HTTPS 隧道并生成带 Bearer token 的端点，供 Claude Web、ChatGPT、Gemini、DeepSeek 等网页 AI 客户端粘贴使用，使其获得对本地项目的读写、编辑、shell 执行、git 操作等工具。提供目录白名单（jail）、审批模式、撤销与回收站、SSE 流式长调用、终端仪表盘与 diff 审查面板；可选 Docker 沙箱将 shell 执行隔离在容器内。需要 Node.js >=18。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 自动创建 Cloudflare Anycast 隧道，复制带 token 的 MCP URL 到剪贴板
- 目录 jail + Bearer token 认证 + 回收站/撤销快照等安全机制
- 文件读写/编辑、shell、git、规划与文档抓取等 MCP 工具集
- 可选 Docker Compose 沙箱（非 root、只读根文件系统、资源限额）

## 适用场景

- 让网页版 Claude/ChatGPT/Gemini 直接操作本地项目文件并跑测试
- 不开端口、不复制粘贴代码地把云端 AI 接到本地开发环境
- 用 Docker 沙箱隔离 AI 对本机 shell 的执行

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L5: **Universal Local-to-Web AI Coding Harness**
> L15:  Securely connect your local codebases and development environments to Claude Web, ChatGPT, Gemini, and DeepSeek in
> L177: Cloud-based AI models cannot safely access files on your physical machine without open ports or copy-pasting code 

## 星数曲线

```mermaid
xychart-beta
    title "Manimaran-tech/bridge 星数(近 11 点)"
    x-axis ["2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-05"]
    y-axis "stars" 0 --> 107
    line [6, 25, 44, 56, 79, 83, 90, 92, 94, 98, 98]
```

2026-11-21 6 → 2026-12-05 98（+92）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-29 · 置信度 high · 依据 README sha `43f8007b7dd9` · [字段定义](../../DATASET.md)*
