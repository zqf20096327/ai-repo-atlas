# Phineas1500/Onhand

⭐ 38 · JavaScript · Apache-2.0 · 推送 2026-12-14 · [GitHub](https://github.com/Phineas1500/Onhand) · [官网](https://useonhand.com) · 个人维护

**浏览器 AI 阅读助手：在当前网页/PDF 上定位并高亮答案**

面向学习与研究场景的浏览器扩展：用户从侧边栏针对当前打开的网页、PDF 或论文提问，助手定位相关位置、滚动、高亮并在上下文中解释，支持保存会话并在之后重放。运行时完全位于扩展内，提供 Onhand Free 免费通道（托管 Worker 转发至 OpenAI，含每日用量上限）、OpenAI Codex OAuth 登录以及自带 API key（OpenAI/Anthropic/Gemini/OpenRouter）三种认证方式，另支持语音模式与 38 项浏览器工具（内容抽取、PDF 检索、高亮、标注、截图等）。安装方式为商店安装或 npm 构建后加载未打包扩展。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 对当前页面/PDF 提问并定位、高亮、滚动到答案原文
- 三种认证模式：Onhand Free 免费通道、OpenAI Codex 登录、Provider API key
- 38 项浏览器运行时工具：PDF 检索、引用定位、高亮标注、状态捕获与恢复
- 语音模式（GPT-Live 1.1）与诊断数据脱敏机制

## 适用场景

- 阅读论文时对当前 PDF 提问并让 AI 高亮对应段落
- 制作带页面标注的复习/重放会话
- 不想上传文件、直接在浏览器内阅读研究资料时提问

## 场景标签

`文档问答` `科研工具` · 领域:知识与检索

## 证据(README 行号)

> L12: - invoke Onhand from the browser extension side panel
> L14: - have Onhand point to the relevant place, scroll to it, highlight it, and explain it in context
> L75: - Provider API-key mode calls the selected provider directly from the extension runtime. Supported providers includ

## 星数曲线

```mermaid
xychart-beta
    title "Phineas1500/Onhand 星数(近 7 点)"
    x-axis ["2026-11-16", "2026-11-22", "2026-11-28", "2026-11-30", "2026-12-03", "2026-12-12", "2026-12-15"]
    y-axis "stars" 32 --> 39
    line [33, 34, 35, 36, 37, 38, 38]
```

2026-11-16 33 → 2026-12-15 38（+5）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-09 · 置信度 high · 依据 README sha `30028be36799` · [字段定义](../../DATASET.md)*
