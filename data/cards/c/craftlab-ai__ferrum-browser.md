# craftlab-ai/ferrum-browser

⭐ 3 · Rust · MIT · 推送 2026-12-13 · [GitHub](https://github.com/craftlab-ai/ferrum-browser) · [官网](https://craftlab-ai.github.io/ferrum-browser/) · 组织维护

**Windows 轻量浏览器，内置广告拦截与 AI 编码工作室**

基于 Rust 的 Windows 桌面浏览器：UI 外壳使用 winit/egui/softbuffer 纯 CPU 2D 渲染（新标签页约 13 MB 内存），网页内容经 Windows 原生 WebView2 运行时按需实例化，支持标签休眠与 InPrivate 窗口。隐私方面提供 6 层 Turbo Shield Pro 拦截：网络广告、追踪器/遥测、CSS 残留广告框、GDPR/LGPD 横幅、URL 跟踪参数剥离与反指纹。内置 Antigravity Agentic Dev Studio，可经 agy CLI 或自备 API key 接入模型进行编码工作。提供 Windows 可执行文件下载与源码构建。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- Rust 原生 UI 外壳约 13 MB 内存，8.4 MB 可执行文件
- 6 层可独立开关的广告/追踪拦截层，SQLite WAL 持久化设置
- Dev Kit 经 agy CLI 零 API key 接入 Antigravity 订阅
- 可选 BYOK 接入 Gemini API、本地 Ollama、OpenAI/OpenRouter

## 适用场景

- 想要低内存占用且带广告拦截的 Windows 浏览器
- 在浏览器分屏中用 AI agent 辅助网页开发
- 屏蔽 Cookie 同意横幅并剥离 URL 跟踪参数

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L5: **Ultra-lightweight Windows desktop browser with a 100% native Rust UI shell (`~13 MB RAM`), Chromium WebView2 engin
> L26: - **Dev Kit — Antigravity Agentic Studio (`Ctrl+Shift+D` / `F11`)**: turn your browser into an AI-driven coding wor

## 星数曲线

```mermaid
xychart-beta
    title "craftlab-ai/ferrum-browser 星数(近 2 点)"
    x-axis ["2026-12-14", "2026-12-15"]
    y-axis "stars" 2 --> 4
    line [3, 3]
```

2026-12-14 3 → 2026-12-15 3（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-15 · 置信度 high · 依据 README sha `15bffc95ce6a` · [字段定义](../../DATASET.md)*
