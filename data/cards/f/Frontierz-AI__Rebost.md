# Frontierz-AI/Rebost

⭐ 52 · Rust · MIT · 推送 2026-12-05 · [GitHub](https://github.com/Frontierz-AI/Rebost) · [官网](https://rebost.ai/) · 组织维护

**本地离线桌面应用：对电脑上的文档提问并给出带引用的回答**

基于 Tauri（Rust + Svelte）构建的 Mac/Windows/Linux 桌面应用，在本地运行 AI 模型回答关于本机文档的问题。核心机制：通过 Shelf 将文件夹接入对话，Chat 检索所选 Shelf 并在每条回答附上指向源文件的引用；首次启动按机器内存推荐并下载模型（GGUF），支持 Recipe 复用提示词与 House rules 全局指令。支持 PDF/Office/EPUB/Markdown 等格式读取，可保存回答为 Word/Markdown/文本。无账户、MIT 许可；网络仅用于下载模型与检查更新，Online 上网功能默认关闭。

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

- 本地生成回答，每条回答附指向源文件的引用
- Shelf 机制将本地文件夹接入对话，读取 PDF/Word/Excel/PowerPoint/EPUB 等格式
- 首次启动按内存推荐模型，拒绝无法运行的模型
- Recipe 保存提示词复用，House rules 全局指令

## 适用场景

- 对本地 PDF、Word、邮件等文档做离线问答
- 团队各装一份，指向共享文件夹做无服务器协作
- 把重复性提问保存为 Recipe 每周套用
- 让 AI 根据文档生成本地保存的报告或摘要

## 场景标签

`文档问答` · 领域:知识与检索

## 证据(README 行号)

> L7: Rebost is a desktop application for Mac, Windows, and Linux. It runs an AI on the machine where it is installed and 
> L9: Documents reach the AI through a Shelf, a folder on the same machine that a conversation can be pointed at. Chat sea
> L11: The first launch offers an AI sized for the machine's memory and downloads it. That file stays on disk, and every l

## 星数曲线

```mermaid
xychart-beta
    title "Frontierz-AI/Rebost 星数(近 9 点)"
    x-axis ["2026-11-07", "2026-11-08", "2026-11-10", "2026-11-12", "2026-11-18", "2026-11-22", "2026-11-23", "2026-11-26", "2026-12-07"]
    y-axis "stars" 37 --> 53
    line [38, 47, 49, 48, 49, 50, 51, 52, 52]
```

2026-11-07 38 → 2026-12-07 52（+14）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-06 · 置信度 mid · 依据 README sha `f8b1b6e993a4` · [字段定义](../../DATASET.md)*
