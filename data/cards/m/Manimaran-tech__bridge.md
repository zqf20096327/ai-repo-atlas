# Manimaran-tech/bridge

⭐ 133 · JavaScript · MIT · 推送 2026-12-07 · [GitHub](https://github.com/Manimaran-tech/bridge) · [官网](https://www.npmjs.com/package/@markmayandi/bridge) · 个人维护 · 中文 README

**把本地代码工作区安全接入 Claude/ChatGPT/Gemini/DeepSeek 的 MCP 桥**

一个本地运行的 Node.js CLI 守护进程：用户选定项目文件夹后，Bridge 启动带 Bearer Token 认证的 MCP 服务器，自动建立 Cloudflare HTTPS 隧道并把认证端点复制到剪贴板，供 Claude Web、ChatGPT、Gemini、DeepSeek 等 Web AI 客户端直接粘贴接入，使其获得对本地项目的读/写/编辑与终端执行能力。安全机制包括目录监狱、审批模式、undo 快照与回收站、可选 Docker 沙箱（非 root、只读根文件系统、资源上限）。提供 npm 安装、npx 直跑、源码运行与 Docker Compose 沙箱四种方式。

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

- 一条认证 MCP URL 接入多种 Web AI 客户端，自动建 Cloudflare 隧道并同步剪贴板
- 文件/Shell/Git 工具集与审批模式（turbo/review/default/auto）
- 目录监狱、Bearer Token 认证、undo 快照与回收站
- 可选 Docker 沙箱：非 root 运行、只读根文件系统、CPU/内存/进程上限

## 适用场景

- 让网页版 AI 客户端直接读写并测试本地代码项目
- 避免为远程 AI 访问而开放本机端口或手动复制粘贴代码
- 用 Docker 沙箱隔离 AI 对本机 shell 的执行
- 通过 Cloudflare named tunnel 获得固定的 MCP 端点

## 场景标签

`编码 Agent` `AI 助手` · 领域:编码与开发

## 证据(README 行号)

> L5: **Universal Local-to-Web AI Coding Harness**
> L15:  Securely connect your local codebases and development environments to Claude Web, ChatGPT, Gemini, and DeepSeek in
> L168: 3. Your AI model now has real-time, sandboxed read, write, edit, and terminal test execution capabilities on your 

## 星数曲线

```mermaid
xychart-beta
    title "Manimaran-tech/bridge 星数(近 19 点)"
    x-axis ["2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-19", "2026-12-20"]
    y-axis "stars" 0 --> 145
    line [6, 25, 44, 56, 79, 83, 90, 92, 94, 98, 109, 117, 121, 123, 126, 130, 132, 133, 133]
```

2026-11-21 6 → 2026-12-20 133（+127）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-09 · 置信度 high · 依据 README sha `82f4a13b96ee` · [字段定义](../../DATASET.md)*
