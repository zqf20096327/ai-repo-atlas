# phuetz/code-buddy

⭐ 54 · TypeScript · NOASSERTION · 推送 2027-01-01 · [GitHub](https://github.com/phuetz/code-buddy) · [官网](https://phuetz.github.io/code-buddy/) · 个人维护

**本地优先的终端 AI 编码 agent，支持 64 家模型接入与桌面端**

以 npm 包分发、在终端运行的编码 agent：读取仓库、编辑代码、执行命令并可通过 `buddy loop` 以验证命令退出码判定任务成败。支持本地 Ollama、ChatGPT 订阅登录与 API key 三类模型通道，并带自动故障切换。另有 Electron 桌面应用 Cowork（独立分发）、`buddy server` 组成的对等 fleet、并行子代理与 propose-only 默认的自我改进层。需要 Node.js ≥ 22.23.4；许可为 Business Source License 1.1。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | `idea` | |

## 能力要点

- 64 家 LLM 接入，其中 30 家免费或本地 $0，带自动故障切换
- 本地推理经 Ollama，或复用已有 ChatGPT 订阅免 API key 登录
- 220+ 工具、`/batch` 并行子代理与 `buddy loop` 验证闭环
- Peer-to-peer fleet：对等节点互相观察事件并调用对方模型（远程工具只读）

## 适用场景

- 让 agent 在本地仓库完成修测试、写代码等任务并用测试命令验证
- 在无 API 账单的本地模型上运行终端编码助手
- 多台机器组成 fleet 互相调用模型与只读工具
- 在 Claude Code / Codex 中安装插件驱动 buddy

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L3: **A local-first AI coding agent that can also run as a fleet, a desktop app, and a companion.**
> L135: Code Buddy combines a terminal coding agent with cloud, gateway and local model routing,
> L149: - **Cowork, a desktop GUI.** An Electron app with a visual workflow runner, a media library and a

## 星数曲线

```mermaid
xychart-beta
    title "phuetz/code-buddy 星数(近 3 点)"
    x-axis ["2026-12-04", "2026-12-18", "2027-01-02"]
    y-axis "stars" 52 --> 55
    line [53, 54, 54]
```

2026-12-04 53 → 2027-01-02 54（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-02 · 置信度 high · 依据 README sha `345da42548b0` · [字段定义](../../DATASET.md)*
