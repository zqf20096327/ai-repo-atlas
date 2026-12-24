# Eynzof/Hermes-CN-Desktop

⭐ 1,847 · TypeScript · NOASSERTION · 推送 2026-12-23 · [GitHub](https://github.com/Eynzof/Hermes-CN-Desktop) · [官网](https://hermesagent.org.cn) · 组织维护 · 中文 README

**Hermes Agent 中文社区的 Windows/macOS 桌面客户端**

基于 Tauri v2、Rust、React 与 TypeScript 构建的桌面端外壳，内含中文社区修改版 Hermes Agent 内核（Hermes-CN-Core）。提供一键安装包（Windows x64 安装器、macOS 双架构 DMG），安装后配置 API Key 或本地模型端点即可使用；支持安装/更新/签名校验/回滚本地内核、聊天流式输出、附件、MCP 工具、Skills、Memory、定时任务、飞书接入、用量统计与运行时诊断。开发需 Rust、Node.js 20+、pnpm 9+。非商业使用采用 PolyForm NC 1.0.0，商业使用需单独授权。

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

- 内置独立内核的安装、更新、签名校验、健康检查与回滚
- 面向 Agent 的 UI：聊天、流式输出、附件、MCP 工具、Skills、Memory、定时任务
- 覆盖云端模型服务商及 Ollama、vLLM、LM Studio、llama.cpp 本地部署方案，并提供飞书接入配置
- Tauri 使用系统 WebView，安装包不打包 Chromium；YOLO 模式开关需二次确认

## 适用场景

- 下载安装包后在 Windows/macOS 上本地运行 Hermes Agent 并对话
- 通过界面管理本地模型服务商配置与内核版本
- 将 Agent 对话与任务接入飞书平台

## 场景标签

`AI 助手` · 领域:对话与助手

## 证据(README 行号)

> L11: Hermes Agent CN Desktop 是 Hermes Agent 中文社区推出的桌面客户端，原生支持 Windows 与 macOS 系统。项目基于 Tauri v2、Rust、React 和 TypeScript 构
> L90: - **一键安装，使用门槛极低**：针对 Windows 和 macOS 用户适配，下载安装后配置 API Key 或本地模型端点即可使用。
> L93: - **面向 Agent 的完整 UI**：支持聊天、流式输出、附件、MCP 工具、Skills、Memory、Profiles、定时任务、LaTeX/Mermaid 渲染和运行时健康面板。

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
*卡片 v1 · prompt 1.4 · 生成 2026-12-22 · 置信度 mid · 依据 README sha `51c6e85cc5e9` · [字段定义](../../DATASET.md)*
