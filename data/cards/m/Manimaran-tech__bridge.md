# Manimaran-tech/bridge

⭐ 98 · JavaScript · MIT · 推送 2026-12-01 · [GitHub](https://github.com/Manimaran-tech/bridge) · [官网](https://www.npmjs.com/package/@markmayandi/bridge) · 个人维护

**把本地代码目录安全接入网页版 AI 客户端的 MCP 工具**

以 Node.js CLI 形式运行：启动后选定本地项目文件夹，自动创建 Cloudflare HTTPS 隧道并附带令牌认证，生成一个可粘贴到 Claude Web、ChatGPT、Gemini、DeepSeek 等 AI 客户端的 MCP 端点，让模型对本地项目执行文件读写、编辑、检索、shell 命令与 git 操作。安全机制包括目录监禁、Bearer 令牌认证、审批模式、撤销快照与回收站，可选 Docker 沙箱隔离 shell 执行。需要 Node.js ≥18；隧道依赖 cloudflared。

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

- 自动创建带认证的 Cloudflare HTTPS 隧道，端点直接复制到剪贴板
- 工具集覆盖文件读写/编辑/检索、shell 命令、git 操作、SSE 流式长调用
- 审批模式、撤销快照与回收站目录、可选 Docker 沙箱（只读根文件系统、资源限额）
- 支持 Cloudflare 命名隧道配置固定 MCP URL

## 适用场景

- 在网页版 AI 客户端里直接读写和修改本地项目代码
- 不想开放端口或手动复制粘贴代码片段地让云端模型操作本地环境
- 用 Docker 沙箱隔离 AI 的 shell 执行以保护宿主机

## 场景标签

`编码 Agent` `Agent 框架` · 领域:Agent 开发

## 证据(README 行号)

> L15:  Securely connect your local codebases and development environments to Claude Web, ChatGPT, Gemini, and DeepSeek in
> L122: Bridge automatically creates an Anycast HTTPS tunnel, attaches your auth token, and copies the authenticated endpo
> L180: * **Native Tool Suite:** Files (`read_file`, `read_files`, `write_file`, `write_files`, `edit_file`, `str_replace_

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
*卡片 v1 · prompt 1.4 · 生成 2026-12-05 · 置信度 high · 依据 README sha `53a282d64bb5` · [字段定义](../../DATASET.md)*
