# Frontierz-AI/Rebost

⭐ 52 · Rust · MIT · 推送 2026-11-27 · [GitHub](https://github.com/Frontierz-AI/Rebost) · [官网](https://rebost.ai/) · 组织维护

**本地运行的桌面 AI，问答本地文档并给出文件引用**

面向 Mac、Windows 与 Linux 的桌面应用（Tauri/Rust/Svelte 构建），在本机运行本地 AI 模型回答文档相关问题。核心机制：通过 Shelf 将本地文件夹接入对话，读取 PDF/Office/OpenDocument/邮件/EPUB 等格式，答案在本地生成并附文件引用与原文段落；支持 Recipe 复用提示词、House rules 常驻指令、可开关的联网查询、本地图片问答与生成 Word/Markdown/文本保存到 Shelf。MIT 许可，无需账号，文档不上传。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `high` | 编译与系统依赖俱全 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 本地生成答案并对每条回答附文件引用与原文段落
- Shelf 文件夹接入支持 PDF/Office/邮件/EPUB/网页存档等格式
- Recipe 复用提示词与 House rules 常驻指令
- 多平台安装包覆盖 Apple 芯片/Intel/ARM64 与 deb/rpm/AppImage

## 适用场景

- 在本机问答和检索 PDF、Word 等本地文档
- 团队各自安装并指向共享文件夹做无服务器协作
- 离线环境下做私密文档摘要与报告生成

## 场景标签

`文档问答` `AI 助手` · 领域:对话与助手

## 证据(README 行号)

> L7: Rebost is a desktop application for Mac, Windows, and Linux. It runs an AI on the machine where it is installed and 
> L9: Documents reach the AI through a Shelf, a folder on the same machine that a conversation can be pointed at. Chat sea
> L64: Chat is the main window. The installed AI answers each question there without the question leaving the machine. A f

## 星数曲线

```mermaid
xychart-beta
    title "Frontierz-AI/Rebost 星数(近 11 点)"
    x-axis ["2026-10-28", "2026-11-02", "2026-11-06", "2026-11-08", "2026-11-10", "2026-11-12", "2026-11-18", "2026-11-22", "2026-11-23", "2026-11-26", "2026-11-30"]
    y-axis "stars" 37 --> 53
    line [39, 41, 38, 47, 49, 48, 49, 50, 51, 52, 52]
```

2026-10-28 39 → 2026-11-30 52（+13）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-30 · 置信度 mid · 依据 README sha `7e3408a5b02e` · [字段定义](../../DATASET.md)*
