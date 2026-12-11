# zwaetschge/plum-code-webui

⭐ 31 · TypeScript · MIT · 推送 2026-11-16 · [GitHub](https://github.com/zwaetschge/plum-code-webui) · 个人维护

**自托管的 Codex/Claude Code 等 CLI 网页与 Android 控制端**

以单个 Docker 容器部署的自托管 Web 界面，为 Codex、Pi、Mistral Vibe、Kimi Code 与 Claude Code 等 CLI 代理提供统一控制端：浏览器与原生 Android（含 Wear OS）两个客户端连接同一后端，提供 WebSocket 流式输出、工具执行审批与时间线、多会话管理、token/费用分析、文件浏览与编辑、Git/GitHub 集成，并内置 ComfyUI 图像生成、Godot、Blender 等 MCP 服务器。后端 Express+Postgres，前端 React；安装走 install.sh 脚本与 docker compose。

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

- 浏览器 + 原生 Android/Wear OS 双客户端连接同一后端
- 多 Provider 会话管理：Codex 默认，Claude Code 为 legacy 选项
- 内置 comfyui-images、android-builder、godot、blender 等 MCP 服务器
- token 用量、费用与缓存效率分析面板

## 适用场景

- 在浏览器或手机上远程管理本机运行的 CLI 编码代理
- 多会话并行开发时统一查看工具执行与审批
- 按 Provider 统计 token 消耗与 API 等价开销

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L3: Self-hosted control center for Codex, Pi, Mistral Vibe, and Claude Code — with **two first-class clients**: a browse
> L50: - Provider-aware streaming responses over WebSocket
> L75: - **Claude Code** (Anthropic) - legacy persistent stream-json provider with a configurable Anthropic-compatible API

## 星数曲线

```mermaid
xychart-beta
    title "zwaetschge/plum-code-webui 星数(近 5 点)"
    x-axis ["2026-11-12", "2026-11-19", "2026-11-28", "2026-12-03", "2026-12-11"]
    y-axis "stars" 27 --> 32
    line [28, 29, 30, 31, 31]
```

2026-11-12 28 → 2026-12-11 31（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-09 · 置信度 mid · 依据 README sha `930bd00443e1` · [字段定义](../../DATASET.md)*
