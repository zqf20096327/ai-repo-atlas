# 333-wg/pi-wm

⭐ 34 · Rust · MIT · 推送 2026-12-30 · [GitHub](https://github.com/333-wg/pi-wm) · [官网](https://wuming-official.pages.dev/) · 个人维护 · 中文 README

**纯 Rust 本地优先 AI 编码工作台：多模型对话与桌面代理**

100% 纯 Rust（tao+wry）构建的本地优先 AI 工作台，无需 Node.js/Electron/Python，安装包约 14 MB。功能覆盖多模型对话（OpenAI 兼容与 Anthropic 流式）、项目文件树与 Git 差异提交、ConPTY/PTY 原生终端、内置分屏预览浏览器、三级 Skills 与 MCP 客户端，以及子任务嵌套与 Agent Teams 多成员协作调度。Pi-Dive 提供屏幕感知操控、隐私涂黑、双击 Esc 急停与本地语音。Windows/macOS 提供安装包，也可从源码用 cargo 构建。费用由用户自选模型服务商结算。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 纯 Rust 原生实现，无 Node.js/Electron/Python 运行时依赖
- Agent Teams 多成员协作、子任务三层嵌套委派与定时调度
- Pi-Dive 看屏桌面代理：隐私涂黑、急停护栏、本地语音
- Skills 三级发现与 MCP stdio/HTTP 双传输客户端

## 适用场景

- 在同一界面完成多模型对话、代码修改与运行诊断
- 用 Agent Teams 把复杂开发任务拆解并行推进
- 让桌面代理看屏操作应用并本地语音交互

## 场景标签

`多智能体` `GUI 自动化` `编码 Agent` · 领域:Agent 开发

## 证据(README 行号)

> L5:  100% 纯 Rust 原生打造的轻量级本地优先 AI 工作台
> L42:  将多模型对话、项目文件树、Git 差异提交、原生终端（ConPTY / Zsh）、内置分屏预览浏览器、Skills 与 MCP 集中在同一界面内完成。
> L96: - **Skills 与 MCP**：支持内置 / 用户全局 / 当前项目三级技能发现，内置 stdio 与 HTTP 双传输 MCP 客户端并带配置 SHA-256 信任校验。

## 星数曲线

```mermaid
xychart-beta
    title "333-wg/pi-wm 星数(近 3 点)"
    x-axis ["2026-12-04", "2026-12-31", "2027-01-02"]
    y-axis "stars" 29 --> 35
    line [30, 34, 34]
```

2026-12-04 30 → 2027-01-02 34（+4）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-02 · 置信度 high · 依据 README sha `9f2c2861bed1` · [字段定义](../../DATASET.md)*
