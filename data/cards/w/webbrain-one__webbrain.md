# webbrain-one/webbrain

⭐ 1,929 · HTML · NOASSERTION · 推送 2026-12-22 · [GitHub](https://github.com/webbrain-one/webbrain) · [官网](https://webbrain.one) · 组织维护

**开源浏览器 AI Agent 扩展：在侧边栏对话、操作页面并执行多步工作流**

WebBrain 是一款运行于 Chrome/Firefox/Edge 的浏览器扩展，把 AI Agent 放在标签页旁的侧边栏中：可读取当前页面（文本、表单、表格、PDF，经无障碍树）、回答问题，或在 Act 模式下点击、输入、导航、上传下载、填写表单，并支持最多 195 步的多步自主工具循环、Vision 截图坐标操作、计划审批、可复用工作流与定时任务。模型可自选：本地 llama.cpp/Ollama 等任意 OpenAI 兼容服务器、云 API 或免配置的托管默认模型，另提供桌面端 Companion 应用。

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

- 三种权限模式（Ask 只读/Act 操作/Dev 页面编辑），按消息自动选择或 /ask /act /dev 手动指定
- 164 张内置 provider 卡片，支持任意 OpenAI 兼容本地服务器（llama.cpp/Ollama/vLLM/LM Studio 等）
- Vision 模式下仅发送屏幕变化部分，支持 retina 与浏览器缩放
- token 感知的自动上下文压缩与保存的工作流复用/导出

## 适用场景

- 让 AI 总结当前页面或查找页内特定信息
- 让 Agent 代为完成网页填表、导航、下载等多步操作
- 对接本地模型在浏览器中做私有推理
- 文献阅读辅助：论文操作、引用草稿（APA/MLA/BibTeX）、多来源对比

## 场景标签

`浏览器自动化` `工作流自动化` `科研工具` · 领域:效率与自动化

## 证据(README 行号)

> L5:  Open-source AI browser agent for chatting with pages, automating tasks, and running multi-step workflows with your 
> L24: WebBrain is a web browser extension that puts an AI agent in a side panel next to
> L26: type, and navigate its way through. It runs on the model you choose — a local

## 星数曲线

```mermaid
xychart-beta
    title "webbrain-one/webbrain 星数(近 27 点)"
    x-axis ["2026-11-24", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23"]
    y-axis "stars" 1733 --> 1946
    line [1750, 1753, 1757, 1758, 1764, 1765, 1781, 1815, 1833, 1847, 1853, 1857, 1858, 1869, 1876, 1880, 1885, 1886, 1889, 1893, 1898, 1903, 1906, 1907, 1911, 1922, 1929]
```

2026-11-24 1,750 → 2026-12-23 1,929（+179）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-21 · 置信度 high · 依据 README sha `156051767368` · [字段定义](../../DATASET.md)*
