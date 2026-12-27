# AliSharjeell/OpenBUA

⭐ 69 · TypeScript · 推送 2026-12-25 · [GitHub](https://github.com/AliSharjeell/OpenBUA) · [官网](www.openbua.com) · 个人维护

**开源浏览器 AI Agent Chrome 扩展：用已有登录态自动执行网页任务**

OpenBUA 是以 Chrome 扩展（Manifest V3）形式构建的自主 AI 浏览器 Agent，直接运行在用户已登录的浏览器会话中，复用现有 cookies 与凭据，无需云端无头容器或远程服务器。支持自主网页研究与结构化表格输出、增量流式预览、表单自动填充、跨社媒发帖、网页邮件撰写发送、多标签页协调、人工处理验证码，以及全局/标签页两级自学习记忆系统。模型接入采用 BYOK 或复用订阅 CLI（ChatGPT via Codex、Claude Code、Cursor 等）。通过 npm ci + npm run build 构建，并以 Load unpacked 方式加载。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `none` | — |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 以 Manifest V3 Chrome 扩展形式在用户已登录浏览器内本地运行
- 自主网页研究与增量流式 Live Research Preview 表格输出
- 自学习记忆系统（Global/Tab 两级记忆 + 建议记忆审核界面）
- HITL 验证码处理：检测 Cloudflare Turnstile/reCAPTCHA/hCaptcha 并由用户手动解决后续跑

## 适用场景

- 在 LinkedIn 等平台自主搜索并汇总结构化候选人表格
- 用已登录的 Gmail/Outlook 会话直接撰写并发送邮件
- 自动填充求职网站（Greenhouse/Lever/Workday）的申请表单
- 通过 WhatsApp 发送任务指令远程驱动浏览器自动化

## 场景标签

`浏览器自动化` · 领域:效率与自动化

## 证据(README 行号)

> L9: **OpenBUA** (Open Browser Use Agent) is an open-source, autonomous AI browser agent built as a Chrome Extension (Man
> L56: Because OpenBUA runs directly in your existing browser, it executes end-to-end autonomous workflows without login b

## 星数曲线

```mermaid
xychart-beta
    title "AliSharjeell/OpenBUA 星数(近 10 点)"
    x-axis ["2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-16", "2026-12-26", "2026-12-27"]
    y-axis "stars" 60 --> 70
    line [61, 62, 63, 64, 65, 66, 67, 69, 68, 68]
```

2026-11-28 61 → 2026-12-27 68（+7）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 high · 依据 README sha `1e551aef6e4d` · [字段定义](../../DATASET.md)*
