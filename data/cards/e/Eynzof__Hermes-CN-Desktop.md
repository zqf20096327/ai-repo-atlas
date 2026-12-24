# Eynzof/Hermes-CN-Desktop

⭐ 1,847 · TypeScript · NOASSERTION · 推送 2026-12-23 · [GitHub](https://github.com/Eynzof/Hermes-CN-Desktop) · [官网](https://hermesagent.org.cn) · 组织维护 · 中文 README

**Hermes Agent 中文社区桌面客户端，Windows/macOS**

Hermes Agent 中文社区推出的桌面端外壳，基于 Tauri v2、Rust、React 与 TypeScript 构建，内含社区修改版 Hermes-CN-Core 内核。提供原生窗口、本地进程与 runtime 管理（安装、签名校验、健康检查、回滚）、运行时诊断、面向 Agent 的聊天/MCP 工具/Skills/Memory/定时任务界面，以及生产模式下 Rust command 代理 REST 与 WS 中继的传输桥。安装包预置 runtime；开发需 Rust、Node.js 20+、pnpm。许可为 PolyForm NC 1.0.0，商业使用需单独授权。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 一键安装包预置 Hermes-CN-Core runtime，含托管下载/更新/签名校验/回滚
- 覆盖云端服务商与 Ollama、vLLM、LM Studio、llama.cpp 等本地部署方案
- YOLO 模式开关需二次确认，自动批准危险命令
- 飞书平台接入配置与用量统计面板

## 适用场景

- 在 Windows/macOS 桌面上管理并运行 Hermes Agent 内核
- 通过图形界面配置模型服务商、Skills 与 Memory
- 接入飞书并查看 Agent 用量与健康状态

## 场景标签

`AI 助手` · 领域:对话与助手

## 证据(README 行号)

> L11: Hermes Agent CN Desktop 是 Hermes Agent 中文社区推出的桌面客户端，原生支持 Windows 与 macOS 系统。项目基于 Tauri v2、Rust、React 和 TypeScript 构
> L86: 本仓库是桌面端外壳。Agent runtime 和 Dashboard 源码位于 Hermes-CN-Core。
> L94: - **中文模型与平台生态**：覆盖主流云端模型服务商和 Ollama、vLLM、LM Studio、llama.cpp 等本地部署方案，并提供飞书等平台接入配置；更多中文生态内容见 Hermes Agent 中文社区。

## 星数曲线

```mermaid
xychart-beta
    title "Eynzof/Hermes-CN-Desktop 星数(近 21 点)"
    x-axis ["2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-12-02", "2026-12-03", "2026-12-05", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-22", "2026-12-23", "2026-12-24"]
    y-axis "stars" 1832 --> 1972
    line [1944, 1945, 1944, 1946, 1947, 1946, 1948, 1952, 1953, 1954, 1957, 1958, 1960, 1961, 1884, 1887, 1888, 1843, 1846, 1847, 1847]
```

2026-11-25 1,944 → 2026-12-24 1,847（-97）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-24 · 置信度 mid · 依据 README sha `fd5e17e14732` · [字段定义](../../DATASET.md)*
