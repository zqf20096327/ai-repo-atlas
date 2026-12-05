# webbrain-one/webbrain

⭐ 1,853 · JavaScript · NOASSERTION · 推送 2026-12-04 · [GitHub](https://github.com/webbrain-one/webbrain) · [官网](https://webbrain.one) · 组织维护 · 中文 README

**开源 AI 浏览器代理扩展：在侧面板执行页面问答与多步自动化**

面向 Chrome、Firefox、Edge 的浏览器扩展，将 AI 代理置于标签页旁的侧面板中，读取当前页面并执行点击、输入、导航等多步任务。提供 Ask/Act/Dev 三种权限模式，按消息自动选择或以斜杠命令切换。模型侧支持多种途径：无需配置的托管默认模型、任何 OpenAI 兼容本地服务器（llama.cpp、Ollama、vLLM、SGLang、LM Studio 等），以及 154 张内置云 API 供应商卡片；提供保存工作流、定时任务、页面轮询监视、演示式工作流教学、上下文自动压缩与本地记忆等机制。从商店安装或从源码加载。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 通过无障碍树读取页面文本、链接、表单、表格与 PDF，避免脆弱选择器
- Ask/Act/Dev 三模式权限控制，Act 前可生成结构化计划待审批
- 支持 OpenAI 兼容本地服务器与 154 张内置云 API 供应商卡片（Chromium 上）
- 成功运行可编译为可复用、可导出的保存工作流；/watch 轮询页面条件触发

## 适用场景

- 让 AI 总结当前页面或提取页面中的链接信息
- 交给代理自动完成表单填写与网站导航任务
- 把常用多步操作录制成可复用工作流定期执行
- 轮询监视某个页面，条件满足时自动执行动作

## 场景标签

`浏览器自动化` · 领域:效率与自动化

## 证据(README 行号)

> L5:  Open-source AI browser agent for chatting with pages, automating tasks, and running multi-step workflows with your 
> L24: WebBrain is a web browser extension that puts an AI agent in a side panel next to
> L26: type, and navigate its way through. It runs on the model you choose — a local
> L67: |**Act**|Clicks, types, navigates, uploads, downloads, fills forms.|

## 星数曲线

```mermaid
xychart-beta
    title "webbrain-one/webbrain 星数(近 26 点)"
    x-axis ["2026-11-02", "2026-11-06", "2026-11-08", "2026-11-10", "2026-11-11", "2026-11-12", "2026-11-13", "2026-11-14", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05"]
    y-axis "stars" 1499 --> 1885
    line [1594, 1531, 1679, 1687, 1690, 1697, 1703, 1706, 1714, 1718, 1719, 1726, 1729, 1731, 1741, 1750, 1753, 1757, 1758, 1764, 1765, 1781, 1815, 1833, 1847, 1853]
```

2026-11-02 1,594 → 2026-12-05 1,853（+259）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-04 · 置信度 high · 依据 README sha `315a5eb46898` · [字段定义](../../DATASET.md)*
