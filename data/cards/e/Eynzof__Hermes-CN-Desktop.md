# Eynzof/Hermes-CN-Desktop

⭐ 1,952 · TypeScript · NOASSERTION · 推送 2026-12-05 · [GitHub](https://github.com/Eynzof/Hermes-CN-Desktop) · [官网](https://hermesagent.org.cn) · 组织维护 · 中文 README

**Hermes Agent 中文社区的跨平台桌面客户端外壳**

基于 Tauri v2、Rust、React 和 TypeScript 构建的桌面客户端，包含中文社区修改版内核 Hermes-CN-Core。桌面端负责原生窗口、本地进程管理、文件对话框、托管内核的安装/更新/签名校验/回滚，以及生产模式下经 Rust 代理的 REST 传输桥。UI 覆盖聊天、MCP 工具、Skills、Memory、定时任务、飞书接入与用量统计等页面。安装包预置 runtime，配置 API Key 或本地模型端点即可使用；商业使用需另行授权。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 内置 Hermes Agent 内核的一键安装、更新、签名校验、健康检查与回滚
- 面向 Agent 的完整 UI：聊天、流式输出、MCP 工具、Skills、Memory、定时任务
- 覆盖云端模型服务商与 Ollama、vLLM、LM Studio、llama.cpp 本地部署方案，并提供飞书接入
- Tauri 系统 WebView 架构，安装包预置内核 runtime

## 适用场景

- 在 Windows/macOS 桌面环境使用 Hermes Agent 的聊天与任务功能
- 接入飞书等平台并管理本地 Agent 内核运行时
- 配置云端 API Key 或 Ollama 等本地模型端点运行 Agent

## 场景标签

`AI 助手` · 领域:对话与助手

## 证据(README 行号)

> L11: Hermes Agent CN Desktop 是 Hermes Agent 中文社区推出的桌面客户端，原生支持 Windows 与 macOS 系统。项目基于 Tauri v2、Rust、React 和 TypeScript 构
> L84: Hermes Agent 已经提供本地 Dashboard。本仓库专注于 Dashboard 之外的桌面体验：原生窗口、本地进程管理、文件对话框、托管运行时安装、运行时诊断，以及生产模式下更安全的 REST 代理层与必要时的 WS
> L93: - **面向 Agent 的完整 UI**：支持聊天、流式输出、附件、MCP 工具、Skills、Memory、Profiles、定时任务、LaTeX/Mermaid 渲染和运行时健康面板。

## 星数曲线

```mermaid
xychart-beta
    title "Eynzof/Hermes-CN-Desktop 星数(近 17 点)"
    x-axis ["2026-11-06", "2026-11-08", "2026-11-10", "2026-11-11", "2026-11-12", "2026-11-13", "2026-11-16", "2026-11-19", "2026-11-22", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-12-02", "2026-12-03", "2026-12-05", "2026-12-06"]
    y-axis "stars" 1686 --> 1976
    line [1710, 1942, 1940, 1941, 1940, 1939, 1941, 1943, 1944, 1945, 1944, 1946, 1947, 1946, 1948, 1952, 1952]
```

2026-11-06 1,710 → 2026-12-06 1,952（+242）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-06 · 置信度 mid · 依据 README sha `ebd4308a761e` · [字段定义](../../DATASET.md)*
