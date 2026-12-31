# StageCodes/openharn

⭐ 5 · JavaScript · MIT · 推送 2026-12-02 · [GitHub](https://github.com/StageCodes/openharn) · 个人维护 · 中文 README

**把 OpenCode 引擎包装成本地桌面 Agent 工作台的 Electron 外壳**

以 DeepSeek Harness（DSH）为外壳、OpenCode 为引擎的桌面客户端：Electron 窗口内启动 Web UI 服务器，通过 opencode-bridge 补丁层经 HTTP/SSE 接入 `opencode serve`，将流式增量、工具调用、权限与用量事件投射为会话日志，提供工作区、会话、对话轨迹与流式渲染，会话跨重启持久化。内置 OpenCode Free 免费模型池（55+ 模型）无需配置 API，也可在应用内添加任意 OpenAI 兼容 Provider。依赖 Node.js ≥ 20 与 OpenCode 2.x；Windows 提供安装包与便携版。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- OpenCode 引擎事件（流式/工具调用/用量）投射为可视化会话轨迹
- 内置 OpenCode Free 模型池（55+ 免费模型）开箱即用
- 应用内对话框添加 OpenAI 兼容 Provider（base URL + API key）
- Windows 提供每用户安装包与免依赖便携 exe 两种分发形态

## 适用场景

- 在桌面窗口中运行 OpenCode agent 并查看工具调用轨迹
- 不想配 API key，直接用免费模型池开始对话
- 为已有 OpenAI 兼容端点接入自定义模型列表
- 用便携版在无 Node.js 环境的 Windows 机器上运行

## 场景标签

`AI 助手` `编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L9: OpenCode engine owns the agent loop, providers, tools, and tool-calls.
> L24:        └─ Cordis patch replaces the built-in agent loop with
> L38: - OpenCode **2.x** — `npm install -g @opencode/cli`

## 星数曲线

```mermaid
xychart-beta
    title "StageCodes/openharn 星数(近 4 点)"
    x-axis ["2026-12-23", "2026-12-24", "2026-12-28", "2026-12-31"]
    y-axis "stars" 2 --> 6
    line [3, 4, 5, 5]
```

2026-12-23 3 → 2026-12-31 5（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-23 · 置信度 high · 依据 README sha `ba6e6c47d566` · [字段定义](../../DATASET.md)*
