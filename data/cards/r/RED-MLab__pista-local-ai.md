# RED-MLab/pista-local-ai

⭐ 10 · Rust · MIT · 推送 2026-12-28 · [GitHub](https://github.com/RED-MLab/pista-local-ai) · 组织维护

**Windows/Linux 本地 AI 模型桌面聊天应用，离线私密**

基于 Rust 与 iced 构建的桌面应用，通过 Ollama 在本机运行 AI 模型进行聊天；聊天、文档与图片均保留在本地，仅安装 Ollama 与下载模型时需要联网。应用可一键安装/启动/停止 Ollama，读取硬件配置并推荐带运行性标签的模型，支持 120+ 模型下载、PDF/Word 等文档问答、图片问答、项目分组、多模式语气与思考过程展示。MIT 许可，提供 Windows 安装包/便携版与 Linux tar.gz 及源码构建。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 一键安装并管理 Ollama，新手引导式上手
- 读取 RAM/显卡/处理器/磁盘并按 Fast/Runs well/Slow 等标签推荐模型
- 支持 120+ 模型下载，也可按名称安装 Ollama 库或 Hugging Face 模型
- 本地文档（PDF/Word/LibreOffice/PowerPoint 等）与图片问答

## 适用场景

- 在本地离线环境与 AI 模型聊天
- 向 AI 询问本地 PDF/文档内容
- 按自己电脑硬件找到能跑的模型
- 按主题组织项目化的持续对话

## 场景标签

`聊天机器人` `文档问答` · 领域:对话与助手

## 证据(README 行号)

> L17: Pista Local AI is a desktop app for chatting with AI models that run on your own computer through Ollama. Your chat
> L23: - **Easy start:** if Ollama is missing, one click installs it. If it isn't running, the app starts it, and stops it
> L5: **A light, native chat app for local AI models, on Windows and Linux.**

## 星数曲线

```mermaid
xychart-beta
    title "RED-MLab/pista-local-ai 星数(近 3 点)"
    x-axis ["2026-12-26", "2026-12-27", "2027-01-01"]
    y-axis "stars" 6 --> 11
    line [7, 10, 10]
```

2026-12-26 7 → 2027-01-01 10（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 high · 依据 README sha `9dbdbae7130f` · [字段定义](../../DATASET.md)*
