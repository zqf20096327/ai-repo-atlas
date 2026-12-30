# beverlymatildausa2/agent-huang

⭐ 13 · JavaScript · 推送 2026-12-26 · [GitHub](https://github.com/beverlymatildausa2/agent-huang) · 个人维护

**浏览器侧栏 AI agent 扩展：替你在 Chrome 中操作网页**

Chrome (Manifest V3) 扩展形式的浏览器 agent，驻留侧栏，可点击、滚动、填表、读标签页、运行 JS、编辑 DOM、截图、下载文件、管理用户脚本与定时任务，并记忆会话。支持任何 OpenAI 兼容 API 端点，内置十余个 provider 的 Base URL 预设与模型选择器。采用三级记忆与自动上下文压缩机制，支持录制操作回放（Records）与技能（Skills）复用。安装需以未打包扩展方式加载 zip；用户需自备 API key 或使用本地模型。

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

- 点击/填表/运行 JS/截图等全套浏览器操作能力，含不可逆操作后复核（UNCONFIRMED 机制）
- 三级记忆（全局/会话/压缩归档）与接近模型上限时自动压缩
- Tampermonkey 兼容的用户脚本管理器与操作录制回放
- 内置多 provider 预设表，支持 NVIDIA NIM、Ollama、LM Studio 等免费/本地端点

## 适用场景

- 让 agent 代为填写表单、整理收件箱并起草回复
- 录制网页操作流程后作为提示注入复用
- 用免费或本地模型在浏览器中运行自动化任务
- 通过定时事件在后台按间隔或指定时间执行任务

## 场景标签

`浏览器自动化` · 领域:效率与自动化

## 证据(README 行号)

> L5: Meet Agent Huang — a free, browser-native AI agent for Chrome (Manifest V3) that lives in your sidebar and actually 
> L9: Works with any OpenAI-compatible API (NVIDIA NIM, OpenAI, Claude, Gemini, OpenRouter, local servers, etc.). Grab a f

## 星数曲线

```mermaid
xychart-beta
    title "beverlymatildausa2/agent-huang 星数(近 2 点)"
    x-axis ["2026-12-27", "2026-12-30"]
    y-axis "stars" 12 --> 14
    line [13, 13]
```

2026-12-27 13 → 2026-12-30 13（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 high · 依据 README sha `54bee7dda439` · [字段定义](../../DATASET.md)*
