# Eynzof/Hermes-CN-Desktop

⭐ 1,843 · TypeScript · NOASSERTION · 推送 2026-12-19 · [GitHub](https://github.com/Eynzof/Hermes-CN-Desktop) · [官网](https://hermesagent.org.cn) · 组织维护 · 中文 README

**Hermes Agent 中文社区桌面客户端，Windows/macOS 一键安装使用**

Hermes Agent 中文社区推出的桌面端外壳，基于 Tauri v2、Rust、React 与 TypeScript 构建，内含社区修改版 Hermes-CN-Core 内核。桌面端负责 Dashboard 之外的原生窗口、本地进程管理、文件对话框、托管内核的安装/更新/签名校验/健康检查/回滚，以及生产模式下的 REST 代理与 WS 中继。提供安装包下载，安装后配置 API Key 或本地模型端点即可使用；内核源码位于独立仓库 Hermes-CN-Core。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 内置独立内核：支持安装、更新、签名校验、健康检查与回滚
- 覆盖聊天、流式输出、附件、MCP 工具、Skills、Memory、定时任务等 Agent UI
- 支持 Ollama、vLLM、LM Studio、llama.cpp 等本地部署方案接入与飞书平台配置
- 提供 YOLO 模式开关，开启需二次确认以自动批准危险命令

## 适用场景

- 下载安装包后在 Windows/macOS 上本地运行 Hermes Agent
- 配置本地模型端点或 API Key 进行对话与任务处理
- 通过飞书接入将 Agent 工作流接入团队平台
- 管理本地 Agent 内核的版本更新与回滚

## 场景标签

`AI 助手` · 领域:对话与助手

## 证据(README 行号)

> L11: Hermes Agent CN Desktop 是 Hermes Agent 中文社区推出的桌面客户端，原生支持 Windows 与 macOS 系统。项目基于 Tauri v2、Rust、React 和 TypeScript 构
> L90: - **一键安装，使用门槛极低**：针对 Windows 和 macOS 用户适配，下载安装后配置 API Key 或本地模型端点即可使用。
> L93: - **面向 Agent 的完整 UI**：支持聊天、流式输出、附件、MCP 工具、Skills、Memory、Profiles、定时任务、LaTeX/Mermaid 渲染和运行时健康面板。

## 星数曲线

```mermaid
xychart-beta
    title "Eynzof/Hermes-CN-Desktop 星数(近 19 点)"
    x-axis ["2026-11-21", "2026-11-22", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-12-02", "2026-12-03", "2026-12-05", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-18", "2026-12-19", "2026-12-20"]
    y-axis "stars" 1832 --> 1972
    line [1943, 1944, 1945, 1944, 1946, 1947, 1946, 1948, 1952, 1953, 1954, 1957, 1958, 1960, 1961, 1884, 1887, 1888, 1843]
```

2026-11-21 1,943 → 2026-12-20 1,843（-100）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-16 · 置信度 mid · 依据 README sha `163b84892c7a` · [字段定义](../../DATASET.md)*
