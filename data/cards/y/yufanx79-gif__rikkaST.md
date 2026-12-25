# yufanx79-gif/rikkaST

⭐ 33 · Kotlin · AGPL-3.0 · 推送 2026-12-23 · [GitHub](https://github.com/yufanx79-gif/rikkaST) · 个人维护 · 中文 README

**安卓原生 AI 聊天客户端，兼容 SillyTavern 角色扮演生态**

基于 RikkaHub 的独立开源分支，Kotlin + Jetpack Compose 原生实现，定位为 SillyTavern 1.19.0 的移动端兼容端：在客户端内原生支持角色卡（.png/.json/.charx/.byaf）、世界书、预设/SPreset、正则、宏、斜杠命令、HTML 交互面板与第三方扩展安装。同时保留原生多模型客户端能力：多协议接入、流式输出、语音对话（多厂商 ASR/TTS）、记忆系统、本地知识库（PDF/DOCX/XLSX）、MCP/Skills、内置 Python 3.12 与 PRoot Linux 工作区。通过 Releases 提供 arm64-v8a APK（Android 8.0+），独立包名可与 RikkaHub 共存，无 Firebase 遥测，含 175 个单元测试文件。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `viral` | AGPL-3.0 |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 对齐 SillyTavern 1.19.0：角色卡/世界书/预设/正则/宏/斜杠命令原生支持
- 多供应商多协议接入：OpenAI、Claude、Gemini、Grok、ChatGPT 登录，多 Key 轮询
- 内置 Python 3.12、PRoot Linux 终端、MCP/Skills 与 19+ 联网搜索
- 长对话 HTML 面板池：分级调度、LRU 淘汰与崩溃自动重建

## 适用场景

- 在安卓手机上原生使用 SillyTavern 角色卡与世界书进行角色扮演
- 导入已有酒馆备份或 RikkaHub 备份无缝迁移到移动端
- 需要一个支持多模型协议、语音对话与联网搜索的安卓 AI 聊天客户端
- 在手机端运行带 HTML 交互面板的复杂角色卡

## 场景标签

`聊天机器人` · 领域:对话与助手

## 证据(README 行号)

> L24: **rikkaST** 是基于 RikkaHub 构建的独立开源分支，使用 Kotlin + Jetpack Compose 原生实现。
> L40: |🤖 **多模型与多协议**|原生支持 OpenAI（Chat Completions / Responses）、Claude、Gemini（含 Vertex AI / Interactions）、Grok、ChatGPT 登录与
> L98: - **多供应商与协议**：OpenAI（Chat Completions & Responses API）、Anthropic Claude、Google Gemini（含 Vertex AI / Interactions AP

## 星数曲线

```mermaid
xychart-beta
    title "yufanx79-gif/rikkaST 星数(近 13 点)"
    x-axis ["2026-11-26", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-03", "2026-12-04", "2026-12-10", "2026-12-17", "2026-12-19", "2026-12-20", "2026-12-22", "2026-12-24", "2026-12-25"]
    y-axis "stars" 18 --> 34
    line [19, 20, 21, 22, 25, 26, 29, 30, 31, 30, 31, 33, 33]
```

2026-11-26 19 → 2026-12-25 33（+14）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `332183d670a5` · [字段定义](../../DATASET.md)*
