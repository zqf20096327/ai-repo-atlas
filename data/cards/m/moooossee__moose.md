# moooossee/moose

⭐ 86 · Rust · GPL-3.0 · 推送 2026-12-16 · [GitHub](https://github.com/moooossee/moose) · [官网](https://moooossee.github.io/) · 个人维护

**Linux 原生 GTK 桌面应用：统一管理本地与云端 AI 对话**

面向 Linux 用户的 GTK4/libadwaita 原生 AI 聊天客户端，可连接本地模型（内置管理 Ollama）或可选云端服务商。功能包括应用内浏览下载模型、附带图片/PDF/文本/代码文件对话、本地文字识别（Tesseract）、本地图像生成与编辑、从对话生成 PDF/表格/演示文稿、聊天文件夹组织、消息编辑重试与版本回退，以及联网搜索与计算工具调用。提供 Local Only 模式阻断远程推理，云端凭据存于桌面密钥环，聊天与文档保存在本机。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `viral` | GPL-3.0 |
| 部署形态 | `None` |  |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 通过 Flathub 分发，Flatpak 版可自动安装并管理 Ollama
- 支持本地图像生成、编辑与放大（可下载模型）
- 文字识别支持多语言下载，读取照片与扫描 PDF
- Local Only 模式与密钥环存储凭据的隐私控制

## 适用场景

- 在 Linux 桌面离线使用本地模型聊天与生成图像
- 向 AI 提问自己的 PDF、截图与代码文件
- 同一客户端内按需切换本地/云端服务商
- 用文件夹组织聊天并把对话导出存档

## 场景标签

`聊天机器人` `文档问答` `图像生成` `OCR` · 领域:对话与助手

## 证据(README 行号)

> L7: Moose lets you chat with local AI models or an optional cloud provider in a native
> L40: - **Choose your connection.** Use Ollama managed by Moose, an existing Ollama instance,

## 星数曲线

```mermaid
xychart-beta
    title "moooossee/moose 星数(近 16 点)"
    x-axis ["2026-11-24", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-30", "2026-12-02", "2026-12-05", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-15", "2026-12-19", "2026-12-21", "2026-12-23"]
    y-axis "stars" 60 --> 88
    line [62, 64, 65, 66, 67, 68, 69, 71, 76, 78, 79, 80, 84, 85, 86, 86]
```

2026-11-24 62 → 2026-12-23 86（+24）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-06 · 置信度 high · 依据 README sha `0b743b9b52ce` · [字段定义](../../DATASET.md)*
