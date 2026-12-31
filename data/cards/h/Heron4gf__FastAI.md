# Heron4gf/FastAI

⭐ 6 · TypeScript · Apache-2.0 · 推送 2026-12-19 · [GitHub](https://github.com/Heron4gf/FastAI) · 个人维护

**Windows 笔记本一键安装的本地离线 AI 聊天助手**

面向 Windows 笔记本的本地 AI 助手：单个安装包，无需账号、云服务或 GPU。程序按设备 RAM 自动挑选并下载模型，首次启动时经 SHA-256 校验，运行时基于 llama.cpp 的 llama-server，外层为 Tauri（React + Rust）桌面应用。内置网页搜索、PDF/Office 文件对话、记忆、技能与 MCP 连接器；模型闲置 3 分钟后自动卸载释放内存。数据存于 %LOCALAPPDATA%\FastAI。安装包尚未签名，SmartScreen 会告警。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | `cpu-ok` | |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 按 RAM 自动选型并下载模型，CPU/GPU 自动调优
- 单安装包免配置，无 API key 与账号
- 内置网页搜索（附来源）、PDF/Office 对话、MCP 连接器
- 模型闲置 3 分钟自动卸载释放内存

## 适用场景

- 在无 GPU 的日常笔记本上离线使用聊天助手
- 与本地 PDF 和 Office 文件对话
- 无法使用云端 API 的环境下搭建私有助手

## 场景标签

`AI 助手` `文档问答` · 领域:对话与助手

## 证据(README 行号)

> L5:  A private AI assistant that runs on your own laptop.
> L16: FastAI picks models that fit your RAM, downloads them, measures what is fastest on your machine and keeps everythin
> L18: Under the hood it runs llama.cpp's `llama-server`, wrapped in a small Tauri app.

## 星数曲线

```mermaid
xychart-beta
    title "Heron4gf/FastAI 星数(近 3 点)"
    x-axis ["2026-12-21", "2026-12-26", "2026-12-31"]
    y-axis "stars" 4 --> 7
    line [5, 6, 6]
```

2026-12-21 5 → 2026-12-31 6（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-20 · 置信度 high · 依据 README sha `d5cb52cc8348` · [字段定义](../../DATASET.md)*
