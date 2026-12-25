# webbrain-one/webbrain

⭐ 1,948 · HTML · NOASSERTION · 推送 2026-12-24 · [GitHub](https://github.com/webbrain-one/webbrain) · [官网](https://webbrain.one) · 组织维护 · 中文 README

**开源浏览器 AI 代理扩展：侧边栏对话页面与多步操作**

WebBrain 是 Chrome/Firefox/Edge 浏览器扩展，在侧边栏内置 AI 代理：读取页面（经无障碍树，含 PDF）、回答提问，并可执行点击、输入、导航、填表等操作。提供 Ask/Act/Dev 三种权限模式与模型自动选模式（可 /ask /act /dev 手动指定），Act 模式可生成待批准计划并运行最多 195 步的自主工具循环。模型由用户选择：默认托管模型 WebBrain Compass 1.0、本地 OpenAI 兼容服务器（llama.cpp/Ollama/vLLM 等）、或大量云端 API。另有截图视觉模式、可复用工作流、定时任务、每标签页会话记忆。附视频下载（FreeSkillz）与桌面伴侣应用。安装走三家官方商店或源码加载。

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

- Ask/Act/Dev 三模式控制代理权限，Act 可生成计划并经批准后执行
- 多步自主工具循环（默认 130 步，上限 195 步）与 token 感知自动压缩
- 165 个内置 provider 卡片，支持本地 OpenAI 兼容服务器与 WebGPU 选项
- 视觉模式：以截图坐标点击/输入，仅回传屏幕变化部分

## 适用场景

- 总结当前页面、查找链接、理解 PDF 与论文
- 让代理代为完成网页表单填写、下载、多步导航
- 通过本地模型在离线环境下使用浏览器 AI 助手
- 保存成功的任务流程并定时轮询页面条件

## 场景标签

`浏览器自动化` `AI 助手` · 领域:效率与自动化

## 证据(README 行号)

> L5:  Open-source AI browser agent for chatting with pages, automating tasks, and running multi-step workflows with your 
> L24: WebBrain is a web browser extension that puts an AI agent in a side panel next to
> L26: type, and navigate its way through. It runs on the model you choose — a local
> L207: - **Multi-step agent** — autonomous tool-use loop, configurable up to 195 steps

## 星数曲线

```mermaid
xychart-beta
    title "webbrain-one/webbrain 星数(近 27 点)"
    x-axis ["2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25"]
    y-axis "stars" 1738 --> 1967
    line [1757, 1758, 1764, 1765, 1781, 1815, 1833, 1847, 1853, 1857, 1858, 1869, 1876, 1880, 1885, 1886, 1889, 1893, 1898, 1903, 1906, 1907, 1911, 1922, 1929, 1936, 1948]
```

2026-11-26 1,757 → 2026-12-25 1,948（+191）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-24 · 置信度 mid · 依据 README sha `4e69f0912128` · [字段定义](../../DATASET.md)*
