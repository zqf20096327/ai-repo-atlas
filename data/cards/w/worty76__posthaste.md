# worty76/posthaste

⭐ 26 · Rust · MIT · 推送 2026-12-02 · [GitHub](https://github.com/worty76/posthaste) · [官网](https://posthaste.ink) · 个人维护

**本地优先的键盘驱动待办笔记应用，可选 AI 润色**

用 Rust 与 Tauri 构建的桌面待办/笔记应用，覆盖 macOS、Windows 和 Linux。数据存于本机单个 SQLite 文件，无账号、无中央服务器、无遥测。功能包括全局快捷键即时捕获、Markdown/JSON 导出导入、自定义外观、步骤拆解、项目分组、回收站、悬浮聚焦条与全键盘快捷键。AI 润色默认关闭，开启后笔记发送至用户自选的服务商，密钥存于系统钥匙串；另有实验性 P2P 设备同步（加密 QUIC）。安装方式为下载安装包或从源码构建（Rust、Node 20+）。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 全局快捷键秒级捕获，窗口预创建隐藏以毫秒级呼出
- 单 SQLite 文件本地存储，无账号无遥测，支持 Markdown/JSON 导出导入
- 可选 AI 润色，支持 Claude、OpenAI、Gemini、OpenRouter、OpenAI 兼容服务器及本机 Ollama，密钥存系统钥匙串
- 实验性 P2P 设备同步，加密 QUIC 直连，中继只见公钥与 IP

## 适用场景

- 两秒内随手记下想法并快速回到工作
- 在不联网、不上传数据的前提下管理每日待办
- 在多台自己的电脑之间点对点同步笔记
- 全键盘操作快速整理今日待办、项目与归档

## 场景标签

`知识库管理` · 领域:知识与检索

## 证据(README 行号)

> L5:  A fast, local-first note &amp; to-do app built in Rust.
> L35: - **AI polish** — optional. Off by default; when you turn it on, your note goes
> L37:  OpenRouter, any OpenAI-compatible server, or Ollama on your own computer.

## 星数曲线

```mermaid
xychart-beta
    title "worty76/posthaste 星数(近 11 点)"
    x-axis ["2026-11-20", "2026-11-21", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-29", "2026-12-02", "2026-12-03", "2026-12-05", "2026-12-19"]
    y-axis "stars" 9 --> 27
    line [10, 11, 12, 16, 17, 20, 21, 24, 25, 26, 26]
```

2026-11-20 10 → 2026-12-19 26（+16）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `773804d0097d` · [字段定义](../../DATASET.md)*
