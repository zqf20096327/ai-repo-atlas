# NikhilDasari6/expobot

⭐ 3 · JavaScript · MIT · 推送 2026-12-26 · [GitHub](https://github.com/NikhilDasari6/expobot) · 个人维护

**划词/截图即解释的桌面悬浮 AI 助手，支持 Gemini 或本地 Ollama**

基于 Electron 的悬浮玻璃拟态桌面覆盖层：选中任意应用中的文本后按 Alt+Shift+E 即可流式获得解释，支持代码片段缺陷定位与复制修复、截图/粘贴/拖拽图像解释（图表、公式、错误对话框），并可多轮追问或一键简化。后端可接 Google Gemini 免费层（自动 503 回退）或本地 Ollama 完全离线运行，另兼容 OpenAI 兼容服务器。提供 Linux/Windows/macOS 安装包，密钥本地存储并启用严格 CSP。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 任意应用中划词快捷键触发流式解释
- 截图/粘贴/拖拽图像解释，支持视觉模型（llama3.2-vision、gemma3、llava 等）
- 自动检测本地 Ollama 并一键连接，零 API key
- 提供 Concise/Detailed/ELI5/Code 四种解释风格与多轮追问

## 适用场景

- 阅读文档时划词即得术语解释而不切换窗口
- 在编辑器中高亮有 bug 的代码段定位原因并复制修复
- 离线环境下用本地模型解释屏幕上的报错信息

## 场景标签

`AI 助手` · 领域:对话与助手

## 证据(README 行号)

> L7:  A lightweight, floating curved liquid-glass desktop overlay that explains highlighted text, small code bugs, and sc
> L25: - **Instant Selection Explanations**: Highlight text in any app and press a shortcut to stream a clear explanation 
> L30:  - **Ollama / Local Offline AI**: Automatically detects local Ollama (`http://localhost:11434/api/tags`), lists you

## 星数曲线

```mermaid
xychart-beta
    title "NikhilDasari6/expobot 星数(近 2 点)"
    x-axis ["2026-12-28", "2026-12-29"]
    y-axis "stars" 2 --> 4
    line [3, 3]
```

2026-12-28 3 → 2026-12-29 3（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 high · 依据 README sha `490c8c0909bf` · [字段定义](../../DATASET.md)*
