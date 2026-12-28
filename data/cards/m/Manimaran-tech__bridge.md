# Manimaran-tech/bridge

⭐ 138 · JavaScript · MIT · 推送 2026-12-26 · [GitHub](https://github.com/Manimaran-tech/bridge) · [官网](https://www.npmjs.com/package/@markmayandi/bridge) · 个人维护 · 中文 README

**把本地代码目录经 MCP 安全暴露给云端 AI 的 CLI 工具**

一个本地到 Web 的 AI 编码桥接工具：启动本地 MCP 服务器并自动创建 Cloudflare HTTPS 隧道，将带 Bearer Token 认证的端点复制到剪贴板，供 Claude Web、ChatGPT、Gemini、DeepSeek 等客户端粘贴接入，从而对指定项目文件夹执行读写、编辑、shell、git 等工具调用。安全机制包括目录越狱限制、审批模式、undo 快照与回收站、Docker 沙箱（非 root、只读根文件系统、资源上限）。支持 npx 直接运行、全局安装与命名隧道固定 URL。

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

- 自动创建 Anycast HTTPS 隧道并复制带 token 的 MCP 端点
- 目录越狱限制、审批模式、undo 快照与回收站等安全机制
- 可选 Docker 沙箱：非 root、只读根文件系统、资源限制
- 提供文件/shell/git/规划等原生工具集与 SSE 流式长调用

## 适用场景

- 让云端 AI 客户端直接读写并测试本地项目代码
- 避免手动复制粘贴代码片段或开放端口
- 用 Docker 沙箱隔离 AI 对本机 shell 的执行

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L5: **Universal Local-to-Web AI Coding Harness**
> L15:  Securely connect your local codebases and development environments to Claude Web, ChatGPT, Gemini, and DeepSeek in
> L183: * **Native Tool Suite:** Files (`read_file`, `read_files`, `write_file`, `write_files`, `edit_file`, `str_replace_

## 星数曲线

```mermaid
xychart-beta
    title "Manimaran-tech/bridge 星数(近 17 点)"
    x-axis ["2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-19", "2026-12-21", "2026-12-23", "2026-12-26", "2026-12-27", "2026-12-28"]
    y-axis "stars" 86 --> 142
    line [90, 92, 94, 98, 109, 117, 121, 123, 126, 130, 132, 133, 135, 136, 137, 138, 138]
```

2026-11-29 90 → 2026-12-28 138（+48）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 high · 依据 README sha `dea5bda4b723` · [字段定义](../../DATASET.md)*
