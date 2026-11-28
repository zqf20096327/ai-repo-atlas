# alexvilelabah/bah-browser

⭐ 108 · TypeScript · MIT · 推送 2026-11-11 · [GitHub](https://github.com/alexvilelabah/bah-browser) · 个人维护

**自然语言驱动网页操作的 Electron 浏览器 agent，支持云端与本地模型**

基于 Electron/Chromium 的浏览器应用：用户输入自然语言命令后，agent 通过 ReAct 循环读取页面（DOM 编号元素与 OCR）、调用结构化工具（click_ref/fill_ref/navigate 等）直至任务完成，点击经由 Chromium sendInputEvent 产生真实鼠标事件。图像生成免 key 开箱即用；聊天与自主 agent 需 DeepSeek/Mistral/NVIDIA NIM 的 key，或本地 Ollama 离线运行。敏感操作（支付/删除/输卡号）前强制请求用户确认，单命令上限 25 步。Windows/macOS 提供安装包，macOS 版未签名且暂无自动更新。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | `idea` | |

## 能力要点

- ReAct 循环 agent：DOM 优先点击，文本/坐标回退，支持 iframe 内元素
- 云端（DeepSeek/Mistral/NVIDIA NIM）与本地离线（Ollama）双路径
- 每标签页独立会话记忆，另有一批零 token 的一次性技能
- 敏感操作确认闸门、立即停止、被验证的填写结果检查

## 适用场景

- 用一句自然语言让 AI 替我完成网页上的多步操作
- 离线环境下用本地 Ollama 模型驱动浏览器自动化
- 每个标签页与 AI 单独对话讨论当前页面内容
- 在真实登录会话中让 agent 执行浏览任务并保留敏感操作确认权

## 场景标签

`浏览器自动化` `图像生成` · 领域:效率与自动化

## 证据(README 行号)

> L5:  AI browser — type in plain language, and the AI autonomously operates the web for you.
> L13: > You give natural-language commands ("open gmail and delete the spam") and the AI operates the browser in your pla
> L55: - **AGENT panel** on the side: type a command → the AI decides step by step until it's done

## 星数曲线

```mermaid
xychart-beta
    title "alexvilelabah/bah-browser 星数(近 5 点)"
    x-axis ["2026-10-26", "2026-11-08", "2026-11-13", "2026-11-20", "2026-11-28"]
    y-axis "stars" 106 --> 110
    line [107, 108, 109, 108, 108]
```

2026-10-26 107 → 2026-11-28 108（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-28 · 置信度 high · 依据 README sha `387a557260f8` · [字段定义](../../DATASET.md)*
