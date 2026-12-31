# Pilgrimagecoding/obsidian-handnote-public

⭐ 26 · TypeScript · MIT · 推送 2026-12-17 · [GitHub](https://github.com/Pilgrimagecoding/obsidian-handnote-public) · [官网](https://community.obsidian.md/plugins/handnote) · 个人维护 · 中文 README

**Obsidian 手写笔记插件：iPad/桌面手写、文档批注与可选 AI 协作**

以 Obsidian 插件形式提供的手写与文档批注工具：支持 Apple Pencil、触控笔、鼠标书写，压感与形状识别，导入 PDF/Word/PowerPoint/Excel 逐页批注，原笔迹保存在 `.handnote` 文件中，笔记同步依赖既有 vault 同步。手写功能独立运行，不需要 AI、MCP、Node.js 或 Chromium。AI 集成为可选项：通过 MCP 服务器（需 Node.js 22.13+ 与沙盒 Chromium）让 agent 读取页面、核对推导、在批注旁添加可编辑对象。手写转文字需下载模型，中文可离线；手写数学识别接入 MyScript，需用户自备密钥。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 压感笔、形状识别笔与无限白板，`.handnote` 文件存于 vault，无账号无自有服务器
- PDF/Word/PPT/Excel 导入逐页批注，原始文档字节与批注保存在单文件内
- 通过 MCP 协议让 vision agent 读取原笔迹页面并与用户协作编辑
- 手写转文字需下载模型；中文可用内置离线引擎，无需下载

## 适用场景

- 在 iPad 上用 Apple Pencil 做课堂笔记并保留原笔迹
- 在 PDF 和 PPT 逐页上手写批注
- 让 AI agent 检查手写推导并给出可编辑的讲解
- 在不同设备间同步阅读进度继续记笔记

## 场景标签

`知识库管理` `OCR` · 领域:知识与检索

## 证据(README 行号)

> L9: **Handwriting works on its own. No AI, MCP, Node.js or Chromium required.**
> L100: ## Read native ink with an AI agent

## 星数曲线

```mermaid
xychart-beta
    title "Pilgrimagecoding/obsidian-handnote-public 星数(近 6 点)"
    x-axis ["2026-12-16", "2026-12-18", "2026-12-20", "2026-12-27", "2026-12-28", "2026-12-31"]
    y-axis "stars" 21 --> 27
    line [22, 23, 24, 25, 26, 26]
```

2026-12-16 22 → 2026-12-31 26（+4）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-20 · 置信度 high · 依据 README sha `410cad5df983` · [字段定义](../../DATASET.md)*
