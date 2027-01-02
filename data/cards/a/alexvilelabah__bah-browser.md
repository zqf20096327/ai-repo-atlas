# alexvilelabah/bah-browser

⭐ 116 · TypeScript · MIT · 推送 2026-12-30 · [GitHub](https://github.com/alexvilelabah/bah-browser) · 个人维护

**开源 AI 浏览器：自然语言指令让 AI 代为操作网页**

基于 Electron + Chromium 的完整浏览器，侧边 AGENT 面板接受自然语言命令，AI 通过 ReAct 循环逐步执行：读取页面 DOM、编号交互元素与 OCR，调用 click_ref/fill_ref/navigate 等结构化工具，点击经由 Chromium sendInputEvent 触发真实鼠标事件。支持逐标签页独立对话、零 token 的一次性技能（批量开视频、按台词跳转、用字幕聊 YouTube）、广告拦截与每日更新的 Safe Browsing。AI 侧图像生成免 key，对话与 agent 需 DeepSeek/Mistral/NVIDIA NIM key 或本地 Ollama。敏感操作前强制请求确认，单命令 25 步上限。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- ReAct 循环 agent，DOM 优先 + 文本 + 坐标三级点击回退
- 图像生成开箱即用免 key；对话/agent 支持 DeepSeek、Mistral、NVIDIA NIM 云端或 Ollama 本地离线
- 真实 Chromium 鼠标事件（sendInputEvent），兼容 React/Vue/反爬站点，支持 iframe 内元素
- 敏感操作（支付/购买/删除/卡号）在所有路径上先暂停请求用户确认

## 适用场景

- 用一句话让 AI 代我打开邮箱清理垃圾邮件这类网页操作
- 不想给 key 时用本地 Ollama 离线跑浏览器 agent
- 同时开多个视频、跳到多视频里某句台词出现的位置
- 带广告拦截与恶意域名提示的日常浏览器使用

## 场景标签

`浏览器自动化` `图像生成` · 领域:效率与自动化

## 证据(README 行号)

> L5:  AI browser — type in plain language, and the AI autonomously operates the web for you.
> L13: > You give natural-language commands ("open gmail and delete the spam") and the AI operates the browser in your pla

## 星数曲线

```mermaid
xychart-beta
    title "alexvilelabah/bah-browser 星数(近 9 点)"
    x-axis ["2026-12-04", "2026-12-10", "2026-12-16", "2026-12-23", "2026-12-26", "2026-12-28", "2026-12-30", "2027-01-01", "2027-01-02"]
    y-axis "stars" 107 --> 117
    line [108, 109, 110, 111, 112, 113, 114, 116, 116]
```

2026-12-04 108 → 2027-01-02 116（+8）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 high · 依据 README sha `90b9a45d8065` · [字段定义](../../DATASET.md)*
