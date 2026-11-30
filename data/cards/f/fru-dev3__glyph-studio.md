# fru-dev3/glyph-studio

⭐ 38 · Swift · MIT · 推送 2026-11-27 · [GitHub](https://github.com/fru-dev3/glyph-studio) · [官网](https://glyph.fru.dev/bot) · 个人维护

**本地优先的 macOS 个人 AI 助手，按人生领域管理记忆**

前身为 Prevail 的桌面 AI 应用：以本地 markdown vault 为基础，按财富、健康、税务、职业等生活领域运行 AI 对话；每条消息被记为 intent，蒸馏为各领域的持久记忆。模型接入支持已安装的 CLI（Claude/Codex/Antigravity/Ollama）或经 OpenRouter 网关自带密钥（200+ 模型），可逐轮切换。支持多模型并行议事（Council）、Telegram 网关、MCP、远程 WebUI 与本地语音转录（whisper-cpp 或 hear）。提供签名公证的 macOS .dmg 与 Windows 安装包，GPL-3.0 许可。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `viral` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- intent ledger → 领域记忆的自学习机制，数据留在本机
- 多模型接入：本地 CLI 或 OpenRouter 网关（200+ 模型）
- Council 多模型并行议事与内置 benchmark 查看器
- 语音转录在本机运行（whisper-cpp/hear），遥测默认关闭

## 适用场景

- 把财富、健康、税务等生活领域的笔记接入 AI 对话
- 在单一界面管理多个模型并按轮切换
- 通过手机 WebUI 语音操作 Mac 上的助手

## 场景标签

`AI 助手` `知识库管理` · 领域:对话与助手

## 证据(README 行号)

> L7: Formerly **Prevail**. Glyph Studio is a private AI harness for your life: a
> L8: local-first macOS app that runs AI per life domain (**wealth, health, tax,
> L47: - **Any model, one cockpit.** Installed CLIs (Claude · Codex · Antigravity · Ollama) **or** bring-your-own via the 

## 星数曲线

```mermaid
xychart-beta
    title "fru-dev3/glyph-studio 星数(近 5 点)"
    x-axis ["2026-10-26", "2026-11-10", "2026-11-18", "2026-11-29", "2026-11-30"]
    y-axis "stars" 36 --> 40
    line [37, 38, 39, 38, 38]
```

2026-10-26 37 → 2026-11-30 38（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-10-25 · 置信度 mid · 依据 README sha `0650183e7f2a` · [字段定义](../../DATASET.md)*
