# Lumacodes/obsidianShe

⭐ 37 · MIT · 推送 2026-12-29 · [GitHub](https://github.com/Lumacodes/obsidianShe) · [官网](https://github.com/Lumacodes/obsidianShe) · 个人维护

**Obsidian 用户：本地 AI 笔记助手 + AES-256-GCM 加密工作区**

基于 Obsidian 的工作区配置包与插件，含 Solarized Osaka Vivid 主题、Neovim 风格 gutter 与 Vim/tmux 分屏键位。Nexus AI 插件读取未保护的 Markdown 笔记，经八阶段本地管线抽取模式与决策，写入可审计的 Nexus Evolving Profile.md，并注入到 Ollama、LM Studio、OpenRouter 等后端的系统提示。另提供 AES-256-GCM 加密 Vault 目录、磁盘文件名混淆、空闲自动锁与 AI/BM25 索引拦截，以及 macOS Cmd+Drag 文本拖拽。通过 git clone 作为 vault 打开或按组件挑选复制到已有 vault。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 本地管线从多日笔记抽取模式生成可审计的人格档案，注入各 AI 后端
- AES-256-GCM 静态加密 + 文件名/子目录磁盘混淆 + 空闲自动锁
- 支持 Ollama/LM Studio/OpenRouter/Antigravity CLI 等后端切换，API key 存 macOS Keychain
- AI 文件修改前强制 side-by-side diff/preview 确认

## 适用场景

- 本地离线模型带着个人上下文写笔记与对话
- 把敏感笔记加密存放并阻止 AI 索引与泄漏
- 用 Neovim 风格键位与分屏组织 Obsidian 工作流

## 场景标签

`知识库管理` · 领域:知识与检索

## 证据(README 行号)

> L22: 1. **Evolving `.md` personality for local LLMs** — Nexus reads your non-protected Markdown notes over time, extract
> L23: 2. **AES-256-GCM `Vault/` lock** — passcode-protects sensitive folders, encrypts files at rest (`NEXUS_ENC_V1`), ob

## 星数曲线

```mermaid
xychart-beta
    title "Lumacodes/obsidianShe 星数(近 3 点)"
    x-axis ["2026-12-31", "2027-01-01", "2027-01-02"]
    y-axis "stars" 24 --> 30
    line [25, 29, 29]
```

2026-12-31 25 → 2027-01-02 29（+4）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-31 · 置信度 high · 依据 README sha `614f6fc32c30` · [字段定义](../../DATASET.md)*
