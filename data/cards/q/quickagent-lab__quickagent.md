# quickagent-lab/quickagent

⭐ 12 · Rust · Apache-2.0 · 推送 2027-01-01 · [GitHub](https://github.com/quickagent-lab/quickagent) · [官网](https://github.com/quickagent-lab/quickagent) · 个人维护

**给开发者与企业嵌入 AI Agent 的纯 Rust SDK 与桌面 IDE**

以 100% Rust 编写的双向可挂载 Agent 工作台：既可作为内置代码编辑器、LSP、终端、Git、DB、SSH、Office/3D 工作室的本地原生桌面应用（基于 iced 0.14，无 Electron），也可将 headless Rust 内核以 HTTP/SSE/MCP 形式嵌入用户自有 Web/原生应用，并按用户角色裁剪 Agent 能力与工具权限。核心机制包括在自研 JS/TS VM 中执行 CodeAct 代码、SQLite 持久化的只读 Observer 守护进程、纯 CPU 的 HermitCrab 向量记忆与可执行 Blueprint CodeKG。个人与团队日常使用免费，需自带 API key。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 双向挂载：插件挂入桌面工作台，或内核嵌入自有应用并按角色裁剪权限
- CodeAct：Agent 生成 JS/TS 在 Rust VM 中执行，宣称 99.6%+ KV-Cache 命中率
- HermitCrab 纯 CPU 向量记忆 + Blueprint CodeKG 可执行知识图谱
- 零 Electron/零 Python 原生工作台：Office 套件、3D Studio、DICOM、SSH 等多个 Studio

## 适用场景

- 给垂直 SaaS（AI PPT、DICOM 工作站）嵌入可控沙箱的 Agent 引擎
- 作为本地原生 AI 编码与办公桌面替代重型 IDE
- 按角色限制终端用户可用的 Agent 工具与文件访问权限

## 场景标签

`Agent 框架` `编码 Agent` · 领域:Agent 开发

## 证据(README 行号)

> L8:  Use it as a lightweight native AI coding &amp; Office/3D/DB/SSH desktop, or embed the QuickAgent kernel directly in
> L38: |**2. QuickAgent inside YOUR App** *(Agent-as-a-Plugin / Embeddable SDK)*|`QuickAgent Kernel ──▶ Your Web / Native 

## 星数曲线

```mermaid
xychart-beta
    title "quickagent-lab/quickagent 星数(近 2 点)"
    x-axis ["2027-01-01", "2027-01-02"]
    y-axis "stars" 11 --> 13
    line [12, 12]
```

2027-01-01 12 → 2027-01-02 12（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-31 · 置信度 high · 依据 README sha `f02b53d8aac6` · [字段定义](../../DATASET.md)*
