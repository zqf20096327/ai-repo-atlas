# makolabs-ai/mako-code

⭐ 15 · TypeScript · NOASSERTION · 推送 2026-12-23 · [GitHub](https://github.com/makolabs-ai/mako-code) · 组织维护

**Rust 原生代码编辑器与终端编码代理，接多后端 LLM**

Mako Labs 开发的约 20MB 原生 Rust 代码编辑器与终端编码代理，由 mako-core（沙箱与守护规则）、mako-ide（Monaco 编辑器桌面 IDE）、mako-cli（终端 Agent）三部分组成。支持接入 Mako 1 Flash、OpenRouter、OpenAI、Anthropic、New-API 及本地 Ollama，Agent 侧提供沙箱防护与 Ask Each 逐项确认模式。以 npm/cargo 安装 CLI，桌面提供 dmg/exe/deb/AppImage 安装包。许可证为 FSL-1.1-ALv2，两年后转为 Apache 2.0。前身名为 ClifCode。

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

- ~20MB 二进制、~80MB 空闲内存的 Rust + Tauri 2 + SolidJS 桌面 IDE
- 内置 Monaco 编辑器（70+ 语言与 LSP）、PTY 终端、git/diff 图与语音输入
- 终端 Agent 支持 one-shot 提示、本地 Ollama 后端、会话恢复与上下文压缩
- macOS Seatbelt 沙箱、审计日志与 Semi-Auto/Ask Each 两种执行模式

## 适用场景

- 在任意仓库用终端 Agent 发起重构或一次性提示
- 本地运行 Ollama 模型进行编码辅助
- 需要轻量原生 IDE 替代 Electron 编辑器的场景

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L3:  ~20MB native Rust code editor and terminal coding agent by Mako Labs. Built for Mako 1 Flash, OpenRouter, OpenAI, A
> L32: - **`mako-ide/` (Desktop IDE):** Monaco editor (70+ languages + built-in LSP), native PTY terminal, built-in Rust g

## 星数曲线

```mermaid
xychart-beta
    title "makolabs-ai/mako-code 星数(近 2 点)"
    x-axis ["2026-12-21", "2026-12-29"]
    y-axis "stars" 14 --> 16
    line [15, 15]
```

2026-12-21 15 → 2026-12-29 15（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-29 · 置信度 high · 依据 README sha `1bd117dff65b` · [字段定义](../../DATASET.md)*
