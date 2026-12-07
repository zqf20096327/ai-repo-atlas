# webbrain-one/webbrain

⭐ 1,858 · JavaScript · NOASSERTION · 推送 2026-12-06 · [GitHub](https://github.com/webbrain-one/webbrain) · [官网](https://webbrain.one) · 组织维护

**给浏览器用户的侧栏 AI 代理：读页面、填表单、自动执行多步任务**

WebBrain 是运行在 Chrome/Firefox/Edge 侧栏的浏览器扩展，内置 AI 代理：通过无障碍树读取页面文本、链接、表单、表格与 PDF，并可点击、输入、滚动、上传下载完成多步任务（最多 195 步的工具循环）。三种模式控制代理权限：Ask 只读回答，Act 操作页面，Dev 增加源码/控制台/网络诊断与可回退编辑。模型由用户选择：默认托管模型 WebBrain Compass 1.0 免配置，也支持本地 OpenAI 兼容服务器（llama.cpp、Ollama、vLLM 等）或各家云端 API，Chromium 上内置 154 张 provider 卡片。从 Chrome/Firefox/Edge 商店安装，或从源码加载。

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

- Ask/Act/Dev 三模式权限控制，支持 /ask、/act、/dev 前缀指定
- 本地 llama.cpp/Ollama/vLLM 等 OpenAI 兼容服务器接入，自动检测上下文窗口并自动压缩
- Vision 模式以截图坐标操作页面，只回传变化区域
- 保存工作流、定时任务 /schedule 与页面轮询 /watch

## 适用场景

- 让代理总结当前页面、提取定价相关链接
- 让代理自动填表单、点按钮完成网页操作
- 轮询监控某个页面，条件满足时自动执行动作
- 把一次成功的操作保存为可复用工作流

## 场景标签

`浏览器自动化` · 领域:效率与自动化

## 证据(README 行号)

> L24: WebBrain is a web browser extension that puts an AI agent in a side panel next to
> L26: type, and navigate its way through. It runs on the model you choose — a local
> L5:  Open-source AI browser agent for chatting with pages, automating tasks, and running multi-step workflows with your 

## 星数曲线

```mermaid
xychart-beta
    title "webbrain-one/webbrain 星数(近 27 点)"
    x-axis ["2026-11-07", "2026-11-08", "2026-11-10", "2026-11-11", "2026-11-12", "2026-11-13", "2026-11-14", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07"]
    y-axis "stars" 1499 --> 1890
    line [1531, 1679, 1687, 1690, 1697, 1703, 1706, 1714, 1718, 1719, 1726, 1729, 1731, 1741, 1750, 1753, 1757, 1758, 1764, 1765, 1781, 1815, 1833, 1847, 1853, 1857, 1858]
```

2026-11-07 1,531 → 2026-12-07 1,858（+327）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-07 · 置信度 mid · 依据 README sha `6a85f352cd46` · [字段定义](../../DATASET.md)*
