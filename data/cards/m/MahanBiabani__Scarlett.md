# MahanBiabani/Scarlett

⭐ 3 · Python · MIT · 推送 2026-12-25 · [GitHub](https://github.com/MahanBiabani/Scarlett) · 个人维护

**可插件扩展的桌面 JARVIS 语音助手**

基于 Electron+React 前端与 Python/FastAPI 后端的桌面 AI 语音助手，将麦克风与摄像头流式传输至 Gemini Live API，提供全双工可打断语音对话、屏幕共享视觉输入与函数调用工具。功能以插件形式组织于 backend/plugins/ 目录，通过 @tool 装饰器注册、自动发现加载，可打包为 .splugin 并经内置插件管理器或 scarlett-cli 安装。内置 SQLite 长期记忆（混合检索）、定时提醒、系统控制、浏览器代理、CAD 生成、MQTT 智能家居等插件。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `high` | 编译与系统依赖俱全 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 实时可打断语音对话，含双向转写与摄像头/屏幕视觉输入
- SQLite 长期记忆，混合语义+全文检索，附记忆浏览窗口
- 插件系统：加文件夹即加功能，支持 .splugin 打包与插件管理器安装
- Web 代理（Playwright）、CAD 生成、智能家居 MQTT、国际象棋等内置插件

## 适用场景

- 搭建可语音对话并实际操作电脑的个人助手
- 通过插件为语音助手扩展新工具能力
- 用语音控制智能家居灯光与门锁
- 自然语言生成并迭代参数化 3D 模型用于 3D 打印

## 场景标签

`语音 Agent` `AI 助手` `Agent 记忆` `浏览器自动化` · 领域:Agent 开发

## 证据(README 行号)

> L9: A personal, Jarvis-style voice assistant with a real-time avatar UI, a live video feed, and a plugin system that let
> L11: Scarlett runs as a small **Electron desktop app** (React frontend) talking to a **Python backend** that streams you
> L35: - A real plugin system: every feature above is a self-contained plugin. Adding a new tool means adding a folder; no

## 星数曲线

```mermaid
xychart-beta
    title "MahanBiabani/Scarlett 星数(近 2 点)"
    x-axis ["2026-12-26", "2027-01-01"]
    y-axis "stars" 2 --> 4
    line [3, 3]
```

2026-12-26 3 → 2027-01-01 3（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 mid · 依据 README sha `d6e8e3775e6d` · [字段定义](../../DATASET.md)*
