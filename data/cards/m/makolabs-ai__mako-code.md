# makolabs-ai/mako-code

⭐ 15 · TypeScript · NOASSERTION · 推送 2026-12-21 · [GitHub](https://github.com/makolabs-ai/mako-code) · 组织维护

**给开发者的 Rust 原生代码编辑器与终端编码 Agent**

Mako Labs 出品的 Rust 原生代码编辑器与终端编码 Agent，前身为 ClifCode。包含桌面 IDE（mako-ide：Monaco 编辑器、原生 PTY 终端、内置 git 与 diff graph、pre-commit 密钥扫描、Agent 侧栏）与终端 Agent（mako-cli：suggest/auto-edit/full-auto 三种自主模式、9 个仓库工具、会话恢复、三级上下文压缩）。后端支持 Mako 1 Flash、OpenRouter、OpenAI、Anthropic、New-API 与本地 Ollama。通过 npm/cargo 安装 CLI，桌面端提供 .dmg/.exe/.deb/.AppImage 安装包；许可为 FSL-1.1-ALv2，两年后转 Apache 2.0。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 桌面 IDE 与终端 Agent 双形态，Rust + Tauri 2 + SolidJS，声明无 Electron、无遥测
- CLI 提供 suggest/auto-edit/full-auto 三种自主模式与 9 个仓库工具
- 后端支持 OpenRouter、OpenAI、Anthropic、New-API 与本地 Ollama
- Monaco 编辑器支持 70+ 语言，内置 git、diff graph 与密钥扫描

## 适用场景

- 在任意仓库终端里用一句话发起重构等代码修改
- 需要本地模型离线运行编码 Agent（--backend ollama）
- 想要低内存占用的桌面代码编辑器加 Agent 侧栏
- 提交前自动扫描代码中的密钥泄露

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L3:  ~20MB native Rust code editor and terminal coding agent by Mako Labs. Built for Mako 1 Flash, OpenRouter, OpenAI, A
> L31: - **`mako-ide/` (Desktop IDE):** Monaco editor (70+ languages), native PTY terminal, built-in Rust git + diff graph
> L32: - **`mako-cli/` (Terminal Agent):** Pure Rust binary with 3 autonomy modes (`suggest`, `auto-edit`, `full-auto`), 9

## 星数曲线

```mermaid
xychart-beta
    title "makolabs-ai/mako-code 星数(近 2 点)"
    x-axis ["2026-12-21", "2026-12-22"]
    y-axis "stars" 14 --> 16
    line [15, 15]
```

2026-12-21 15 → 2026-12-22 15（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-22 · 置信度 high · 依据 README sha `b0bf9602ef66` · [字段定义](../../DATASET.md)*
