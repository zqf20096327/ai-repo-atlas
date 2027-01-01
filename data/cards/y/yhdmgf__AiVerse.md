# yhdmgf/AiVerse

⭐ 58 · Kotlin · GPL-3.0 · 推送 2026-12-31 · [GitHub](https://github.com/yhdmgf/AiVerse) · [官网](https://aivapp.cn) · 个人维护 · 中文 README

**Android 手机上的 AI Coding Agent，内置 Linux 开发环境**

面向 Android 设备的 AI 编程代理应用：通过 Termux+PRoot 运行 Alpine Linux 容器作为本地执行后端，也可切换远程 SSH 后端操作远端项目。Agent 具备文件读写、Shell 执行、代码与网页搜索、图片识别、子代理并行、检查点回滚、MCP 工具扩展等能力，并内置浏览器、Git 可视化、SFTP 同步与 Token 用量统计。不内置模型、不绑定供应商，需用户自行配置 OpenAI/Anthropic/Gemini 协议的模型、密钥与端点。提供 APK 安装包，支持插件系统扩展工具、技能与供应商。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `viral` | GPL-3.0 |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 本地 Alpine Linux 容器（Termux+PRoot）与远程 SSH 双执行后端
- Agent 工具集：文件读写、Shell 执行、子代理并行、检查点回滚、MCP 扩展
- 模型无关：兼容 OpenAI/Anthropic/Gemini 三类协议，多 Key 轮换
- 插件系统支持第三方注册工具、技能、供应商与 MCP 服务器

## 适用场景

- 在手机上完成写代码、调试到构建的完整开发流程
- 把远程服务器项目当作移动工作站的执行后端
- 按项目配置不同模型供应商并统计 Token 用量
- 通过插件扩展 AI 工具与界面入口

## 场景标签

`编码 Agent` `Agent 框架` · 领域:Agent 开发

## 证据(README 行号)

> L30: AiVerse 是运行在 Android 上的通用 AI Coding Agent，把一套完整的 Linux 开发环境装进手机：内置 Alpine Linux 容器与终端，AI Agent 能读写文件、执行 Shell 命令、运行
> L32: 上手无需任何准备：装上 App、在「AI 供应商」配好模型即可直接开发，不用电脑，也不用自己搭建环境。AiVerse 不内置模型、不绑定供应商，支持 OpenAI / Anthropic / Gemini 三类协议与自定义供应商，

## 星数曲线

```mermaid
xychart-beta
    title "yhdmgf/AiVerse 星数(近 15 点)"
    x-axis ["2026-12-02", "2026-12-04", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-18", "2026-12-20", "2026-12-22", "2026-12-28", "2026-12-31", "2027-01-01"]
    y-axis "stars" 20 --> 61
    line [23, 24, 25, 26, 29, 32, 35, 38, 42, 45, 46, 47, 46, 56, 58]
```

2026-12-02 23 → 2027-01-01 58（+35）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-25 · 置信度 high · 依据 README sha `2f72a358e6ff` · [字段定义](../../DATASET.md)*
