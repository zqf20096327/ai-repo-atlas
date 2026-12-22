# AliSharjeell/OpenBUA

⭐ 69 · TypeScript · 推送 2026-12-20 · [GitHub](https://github.com/AliSharjeell/OpenBUA) · [官网](www.openbua.com) · 个人维护

**本地运行于已登录浏览器的自主 AI 浏览器代理 Chrome 扩展**

以 Chrome 扩展（Manifest V3）形式运行的开源自主浏览器代理：在用户已登录的浏览器会话内执行网页研究、结构化表格汇总、表单填写、邮件草拟发送与多平台社媒发帖。核心机制包括 DOM 实时感知与多步导航、合成事件表单填充、增量流式的 Live Research Preview、自学习记忆系统（Global/Tab 两级）与人机协作的 CAPTCHA 处理。模型接入采用 BYOK/BYOS：直接 API 字段或经 CLI 订阅（ChatGPT via Codex、Claude Code 等）。安装需 npm 构建后以 Load unpacked 加载。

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

- 在已登录浏览器会话内执行自主工作流，数据不离开本机
- 录制工作流生成示例（上限 120 步）供对话复用
- 自学习记忆：Global/Tab 两级，建议记忆可审核
- HITL 验证码处理：检测 Cloudflare Turnstile/reCAPTCHA/hCaptcha 等并暂停待人工解决

## 适用场景

- 在 LinkedIn 等平台跨页搜索并汇总结构化候选人表格
- 用已登录 Gmail 自动草拟并批量发送外联邮件
- 对 Greenhouse/Workday 等招聘门户自动填写申请表单
- 一条指令向多个社媒平台发布媒体与文案

## 场景标签

`浏览器自动化` · 领域:效率与自动化

## 证据(README 行号)

> L9: **OpenBUA** (Open Browser Use Agent) is an open-source, autonomous AI browser agent built as a Chrome Extension (Man
> L11: Built with **`@earendil-works/pi-agent-core`** and **`@earendil-works/pi-ai`**, OpenBUA equips AI models with real-

## 星数曲线

```mermaid
xychart-beta
    title "AliSharjeell/OpenBUA 星数(近 10 点)"
    x-axis ["2026-11-23", "2026-11-26", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-16", "2026-12-22"]
    y-axis "stars" 59 --> 70
    line [60, 61, 62, 63, 64, 65, 66, 67, 69, 69]
```

2026-11-23 60 → 2026-12-22 69（+9）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-21 · 置信度 high · 依据 README sha `13156951d719` · [字段定义](../../DATASET.md)*
