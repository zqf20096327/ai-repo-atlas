# jimmytherat33/agent-huang

⭐ 21 · JavaScript · 推送 2026-12-23 · [GitHub](https://github.com/jimmytherat33/agent-huang) · 个人维护

**Chrome 侧边栏浏览器自动化 AI agent 扩展**

面向 Chrome 的 Manifest V3 侧边栏扩展，通过 OpenAI 兼容 API 驱动模型执行浏览器操作：点击、滚动、填表、读标签页、运行 JS、编辑 DOM、截图、下载文件、管理用户脚本与定时任务。提供三级记忆与上下文压缩、会话管理、可复用技能、操作录制回放与跨站点记录注入，本地数据存于扩展存储。需自备 API key 或使用本地模型，通过加载解压包安装。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `none` | — |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 浏览器操作控制：点击/填表/运行 JS/编辑 DOM/截图/下载
- 三级记忆体系与近模型上限的自动上下文压缩
- 操作录制（含 shadow DOM 选择器与全帧捕获）可注入后续提示
- 兼容任意 OpenAI-compatible 端点，含本地 Ollama/LM Studio

## 适用场景

- 让 agent 代为操作网页表单与信息收集
- 录制一次操作流程后让 agent 在其他任务中复用
- 通过定时任务让 agent 在后台定期执行页面操作

## 场景标签

`浏览器自动化` · 领域:效率与自动化

## 证据(README 行号)

> L5: Meet Agent Huang — a free, browser-native AI agent for Chrome (Manifest V3) that lives in your sidebar and actually 
> L7: It can click, scroll, fill forms, read tabs, run JS, edit the DOM, take screenshots, download files, manage userscri
> L9: Works with any OpenAI-compatible API (NVIDIA NIM, OpenAI, Claude, Gemini, OpenRouter, local servers, etc.). Grab a f

## 星数曲线

```mermaid
xychart-beta
    title "jimmytherat33/agent-huang 星数(近 6 点)"
    x-axis ["2026-12-10", "2026-12-12", "2026-12-19", "2026-12-20", "2026-12-23", "2026-12-24"]
    y-axis "stars" 13 --> 22
    line [14, 15, 16, 18, 21, 21]
```

2026-12-10 14 → 2026-12-24 21（+7）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-21 · 置信度 high · 依据 README sha `dcd3fc15d012` · [字段定义](../../DATASET.md)*
