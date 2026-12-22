# BAILU-04/Pop

⭐ 23 · Swift · MIT · 推送 2026-12-21 · [GitHub](https://github.com/BAILU-04/Pop) · [官网](https://bailu-04.github.io/Pop/) · 个人维护 · 中文 README

**macOS 划词翻译与截图 OCR 工具，支持本地词典与自定义 AI 服务**

面向 macOS 用户的划词翻译、屏幕框选 OCR 与本地查词工具：按快捷键取词调用系统翻译，OCR 默认使用本机 Apple Vision 无需云 API Key，ECDICT 词典随安装包提供离线查询。可自行配置 OpenAI 兼容接口及 Gemini、Claude、Ollama 等服务作为翻译后端，API Key 存于钥匙串。提供 DMG/ZIP 安装包（macOS 15+，Apple Silicon/Intel），开发者可用 Xcode 与 Swift 工具链从源码构建；发布包当前未经 Apple 公证。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 划词翻译（⌥D）、截图 OCR（⌥⇧S）、本地查词（⌥A）三场景快捷键操作
- OCR 默认本机 Apple Vision，词典随包离线提供，均无需云 API Key
- 支持 OpenAI 兼容接口、Gemini、Claude、Ollama 等可配置翻译服务
- 提供 PopClip / Raycast / Alfred 集成包与 .bobplugin 部分插件 API

## 适用场景

- 阅读外文网页或文档时快速划词翻译并复制结果
- 从截图或本地图片中提取可编辑的文字
- 不联网、不申请 API Key 的情况下查英语单词释义
- 将自建或本地大模型服务接入划词翻译流程

## 场景标签

`OCR` · 领域:感知与多模态

## 证据(README 行号)

> L3: 在不同应用中快速取词、翻译和识别图片文字，支持本地词典及自定义 AI 服务。
> L25: 在 OCR 窗口点击「截图 OCR」，拖动框选包含文字的区域，检查、编辑并复制识别结果。默认使用本机 Apple Vision，无需个人云 API Key；屏幕框选需要录屏权限。也可以从菜单栏选择「选图 OCR…」读取本地图片。
> L75: - **服务**：OpenAI 兼容接口、DeepSeek、Gemini、Claude、Ollama 等；可配置 URL、模型、密钥与提示词。Gemini、Claude、Ollama 有各自原生协议，不能把所有地址混填到同一种协议

## 星数曲线

```mermaid
xychart-beta
    title "BAILU-04/Pop 星数(近 2 点)"
    x-axis ["2026-12-21", "2026-12-22"]
    y-axis "stars" 22 --> 24
    line [23, 23]
```

2026-12-21 23 → 2026-12-22 23（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-22 · 置信度 high · 依据 README sha `6f04e6f73c20` · [字段定义](../../DATASET.md)*
