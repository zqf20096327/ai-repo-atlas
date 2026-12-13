# kivio-app/kivio

⭐ 651 · Rust · GPL-3.0 · 推送 2026-12-12 · [GitHub](https://github.com/kivio-app/kivio) · [官网](https://kivio-desktop.xyz) · 个人维护 · 中文 README

**编排本地编码 CLI 与内置 Rust Agent 的桌面工作台**

Tauri/Rust 构建的 macOS/Windows 桌面应用，把本机已装的 10 款编码 CLI（Claude Code、Codex、OpenCode 等）纳入同一工作台调度，支持跨 CLI 派工、Git Worktree 隔离与行级 Diff 审查；内置纯 Rust Agent 引擎支持 32 路并发子代理、多模型对比与本地模型接入。另含托盘常驻的翻译、截图 OCR、Lens 视觉问答，以及数字员工、IM 消息渠道、自动化画布与论文精读扩展。数据保存在本机，无需注册账号，自带 API Key 或订阅使用。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `viral` | GPL-3.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 自动探测并编排 10 款本地编码 CLI，支持导入原生会话续聊
- 纯 Rust 内置 Agent 引擎，最高 32 路并发子代理，支持本地模型（Ollama/vLLM/LM Studio）
- 四重翻译模式与系统/离线双 OCR，全局热键调用
- 13 大 IM 平台消息渠道接入与类 n8n 自动化画布

## 适用场景

- 在一个工作台里切换和编排本机多个编码 CLI 并审查代码改动
- 用 API Key 或本地模型跑内置 Agent 与子代理
- 全局热键做屏幕截图翻译与视觉问答
- 把 Agent 数字员工接入飞书/微信/QQ 等 IM

## 场景标签

`编码 Agent` `OCR` `工作流自动化` · 领域:效率与自动化

## 证据(README 行号)

> L20: 不必替换本机已装好的 Claude Code、Codex 或 Antigravity——Kivio 用一个 **~33 MiB** 的原生桌面应用，把 **10+ 本地编码 CLI 调度与跨代理派工**、**纯 Rust 内置 A
> L42: - **支持 10 款外部 CLI 代理** — 自动探测本机 `Claude Code`、`Codex CLI`、`Antigravity`、`Gemini CLI`、`OpenCode`、`Grok CLI`、`Kimi CL
> L49: 除编排外部 CLI 代理外，Kivio 内置自研纯 Rust 引擎 `kivio-agent-sdk`。直接使用 API Key、中转服务或本地模型（Ollama / vLLM / LM Studio）时，内置运行时的工具循环与最

## 星数曲线

```mermaid
xychart-beta
    title "kivio-app/kivio 星数(近 4 点)"
    x-axis ["2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13"]
    y-axis "stars" 615 --> 654
    line [618, 642, 644, 651]
```

2026-12-09 618 → 2026-12-13 651（+33）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-13 · 置信度 low · 依据 README sha `8bb8c0306ce5` · [字段定义](../../DATASET.md)*
