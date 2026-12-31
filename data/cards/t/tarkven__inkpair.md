# tarkven/inkpair

⭐ 3 · TypeScript · NOASSERTION · 推送 2026-12-30 · [GitHub](https://github.com/tarkven/inkpair) · [官网](https://tryinkpair.pages.dev) · 个人维护

**面向学习者的实时语音白板，AI 边讲解边同步作画**

开源的白板式 AI 应用：用户通过语音或文字与 AI 交互，AI 按因果叙事顺序在无限画布上同步绘制轮廓、箭头与标注，笔画锁定到预取的 TTS 音频时间轴。支持拖入 PDF、代码文件、Mermaid 图触发讲解或批改，选中元素可就地提问或测验。提供三种运行方式：零安装网页 Demo、pnpm 本地开发、Docker 单容器自托管；API key 由用户自带并存于浏览器本地，也可指向 Ollama 等本地推理后端实现全本地栈。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | NOASSERTION |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- AI 讲解与作画同步：笔画锁定 audio.currentTime，160 ms 笔迹提前量
- 全双工实时语音会话，支持打断（barge-in）与非阻塞工具执行
- BYOK 或指向 Ollama/llama.cpp/vLLM 等本地后端，可 100% 本地运行
- 通过 MCP 服务器让 Claude Code/Codex 等外部 agent 以角色令牌接入画布

## 适用场景

- 丢入 PDF 或代码文件，让 AI 边讲边画地做可视化讲解
- 画系统架构图时让 AI 圈出瓶颈并给出草拟修改
- 学生用 Quiz me 模式对选中内容自测
- 自托管带多人协作的语音白板

## 场景标签

`语音 Agent` · 领域:对话与助手

## 证据(README 行号)

> L3:  Open-source voice &amp; text AI whiteboard where an AI teammate draws in sync as it explains.
> L20: - **Synced Story (Plan-then-Speak Lockstep):** For typed prompts, walkthroughs, and explanations, Inkpair plans a m
> L24: - **BYOK & 100% Local Stack:** Save your own `GEMINI_API_KEY` or `OPENAI_API_KEY` locally in the browser, or point 

## 星数曲线

```mermaid
xychart-beta
    title "tarkven/inkpair 星数(近 2 点)"
    x-axis ["2026-12-30", "2026-12-31"]
    y-axis "stars" 2 --> 4
    line [3, 3]
```

2026-12-30 3 → 2026-12-31 3（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-30 · 置信度 high · 依据 README sha `ea920b137a48` · [字段定义](../../DATASET.md)*
