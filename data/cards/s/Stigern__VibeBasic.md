# Stigern/VibeBasic

⭐ 24 · TypeScript · MIT · 推送 2026-12-09 · [GitHub](https://github.com/Stigern/VibeBasic) · [官网](https://stigern.net/) · 个人维护

**面向 VB6 开发者的跨平台复古 IDE：表单设计+AI 助手**

以 Tauri 构建的 Visual Basic 6 复刻 IDE，支持 macOS、Windows、Linux。提供 Windows 98 风格界面、表单设计器、VB6 语言解释、61 种控件、.vbp 工程导入（含 .frm/.frx/.bas/.cls）、断点调试、生成独立可执行程序。AI 部分位于 AI 菜单：连接任意 OpenAI 兼容服务器（本地 Ollama/LM Studio/vLLM 或云端 DeepSeek/OpenRouter/OpenAI），提供 AI Wizard 从描述生成程序、Ask AI 改代码、运行时错误修复、迭代改进等。发布物为未签名的 zip/installer/deb/AppImage。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 表单设计器与 VB6 语言运行时，可读取 .vbp 工程并生成独立可执行文件
- 61 种控件，含自有 2D/3D 游戏控件（配方式 sprite/model/terrain，无需素材文件）
- AI 助手支持任意 OpenAI 兼容服务器，含本地模型发现（LAN/Tailscale）
- AI Wizard 从文字描述生成完整程序并可持续改进

## 适用场景

- 在新系统上继续维护或编写 VB6 风格程序
- 用自然语言描述生成小游戏或工具程序
- 接入本地 Ollama 等离线模型辅助写代码

## 场景标签

`代码生成` · 领域:编码与开发

## 证据(README 行号)

> L5: A Visual Basic 6 clone for macOS, Windows and Linux, with the authentic Windows 98 look and a built-in AI assistant 
> L38: - **AI assistant** (all of it in the **AI** menu): works with any OpenAI-compatible server: local ones such as Olla
> L78: ## Download

## 星数曲线

```mermaid
xychart-beta
    title "Stigern/VibeBasic 星数(近 8 点)"
    x-axis ["2026-11-21", "2026-11-29", "2026-12-05", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-17", "2026-12-20"]
    y-axis "stars" 17 --> 25
    line [18, 19, 20, 21, 22, 23, 24, 24]
```

2026-11-21 18 → 2026-12-20 24（+6）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-20 · 置信度 mid · 依据 README sha `5bf8f1687019` · [字段定义](../../DATASET.md)*
