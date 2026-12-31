# Eynzof/Hermes-CN-Desktop

⭐ 1,850 · TypeScript · NOASSERTION · 推送 2026-12-30 · [GitHub](https://github.com/Eynzof/Hermes-CN-Desktop) · [官网](https://hermesagent.org.cn) · 组织维护 · 中文 README

**Hermes Agent 中文社区的 Windows/macOS 桌面客户端**

基于 Tauri v2、Rust、React 和 TypeScript 构建的桌面端外壳，包含 Hermes-CN-Core 中文社区修改版内核。提供原生窗口、本地进程管理、托管运行时安装、运行时诊断与 REST 代理/WS 中继；界面覆盖多 Agent 群聊、看板任务流转、Bot 模式名册、Skills/Memory 管理、飞书接入和用量统计。安装包预置内核 runtime，配置 API Key 或本地模型端点后使用；由 Hermes Agent 中文社区维护，商业使用需单独授权。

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

- 多 Agent 群聊协作与应用内原生看板任务流转
- 一键接入飞书、微信、钉钉的 Bot 模式与常驻后台网关
- 覆盖云端服务商及 Ollama、vLLM、LM Studio、llama.cpp 本地部署方案
- 内置内核支持 Ed25519 签名校验、健康检查与回滚

## 适用场景

- 在 Windows/macOS 上以图形界面运行和管理 Hermes Agent
- 多个智能体进群聊协作并可视化看板管理任务
- 将 Agent 接入飞书等国内办公平台

## 场景标签

`多智能体` · 领域:Agent 开发

## 证据(README 行号)

> L92: Hermes Agent 已经提供本地 Dashboard。本仓库专注于 Dashboard 之外的桌面体验：原生窗口、本地进程管理、文件对话框、托管运行时安装、运行时诊断，以及生产模式下更安全的 REST 代理层与必要时的 WS
> L94: 本仓库是桌面端外壳。Agent runtime 和 Dashboard 源码位于 Hermes-CN-Core。
> L104: - **中文模型与平台生态**：覆盖主流云端模型服务商（含火山方舟 Ark 等）和 Ollama、vLLM、LM Studio、llama.cpp 等本地部署方案；更多中文生态内容见 Hermes Agent 中文社区。

## 星数曲线

```mermaid
xychart-beta
    title "Eynzof/Hermes-CN-Desktop 星数(近 19 点)"
    x-axis ["2026-12-01", "2026-12-02", "2026-12-03", "2026-12-05", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-22", "2026-12-23", "2026-12-25", "2026-12-27", "2026-12-31"]
    y-axis "stars" 1832 --> 1972
    line [1947, 1946, 1948, 1952, 1953, 1954, 1957, 1958, 1960, 1961, 1884, 1887, 1888, 1843, 1846, 1847, 1846, 1845, 1850]
```

2026-12-01 1,947 → 2026-12-31 1,850（-97）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-31 · 置信度 mid · 依据 README sha `68c82486b0a3` · [字段定义](../../DATASET.md)*
