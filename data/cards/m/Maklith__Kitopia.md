# Maklith/Kitopia

⭐ 29 · C# · GPL-3.0 · 推送 2026-12-24 · [GitHub](https://github.com/Maklith/Kitopia) · 个人维护 · 中文 README

**开源桌面效率工具箱：快捷启动、搜索、截屏 OCR 与可视化自动化**

基于 Avalonia 的 GPL-3.0 桌面生产力工具箱，通过 Alt+Space 启动应用、搜索文件、预览 PDF；支持语义照片/文档搜索（需 KitopiaSemanticSearch 插件、本地 ONNX 推理后端与本地索引）、区域截屏、本地 OCR、批量重命名、局域网聊天与文件传输。提供节点式可视化 scenario 编排，可手写或经 MCP 协议由 AI 助手起草草稿；MCP 服务器默认关闭，保存/运行/读取结果分权限授权。Windows 提供安装包与便携版，Linux 支持部分功能，Android 提供 LAN 传输应用。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `viral` | GPL-3.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- Alt+Space 启动应用、搜文件、拼音匹配、PDF 预览，全盘搜索配合 Everything
- 本地 OCR、HDR 截屏、滚动长截图、区域录屏（KitopiaEx/KitopiaFfmpeg 插件）
- 语义搜索：本地 ONNX 后端（CPU/GPU/OpenVINO）+ 本地索引，文件与嵌入不出本机
- 节点式可视化 scenario 编排，MCP 服务器支持 AI 助手起草并分权限审批

## 适用场景

- 一个快捷键统一管理应用启动、文件搜索和 PDF 预览
- 截图后本地 OCR 提取文字并翻译到剪贴板
- 局域网内无登录传输消息和文件到手机
- 把重复操作串成可视化场景，或让 AI 助手代为起草

## 场景标签

`语义搜索` `OCR` · 领域:知识与检索

## 证据(README 行号)

> L5: Kitopia is an open-source (GPL-3.0) desktop productivity toolbox. Press `Alt + Space` to launch apps, search files, 
> L37: Switch between list and split preview views, match apps by Pinyin, pin favorites, or paste a path to open it. Full-
> L113: An assistant supporting the Model Context Protocol (MCP) can draft scenarios for you to review. Kitopia's MCP serv

## 星数曲线

```mermaid
xychart-beta
    title "Maklith/Kitopia 星数(近 3 点)"
    x-axis ["2026-11-26", "2026-12-02", "2026-12-25"]
    y-axis "stars" 27 --> 30
    line [28, 29, 29]
```

2026-11-26 28 → 2026-12-25 29（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-25 · 置信度 high · 依据 README sha `f5415a9df55b` · [字段定义](../../DATASET.md)*
