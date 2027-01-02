# xiaohuzai/browsa

⭐ 19 · JavaScript · MIT · 推送 2026-12-27 · [GitHub](https://github.com/xiaohuzai/browsa) · [官网](https://xiaohuzai.github.io/browsa/) · 个人维护 · 中文 README

**浏览器侧边栏 AI 助手：附加当前页面与你的 LLM/Agent 对话**

Chrome/Edge 侧边栏扩展，把正在浏览的文章、视频、PDF、Office 文档附加进对话，由用户自配的 LLM 或 Agent 读取并回答。支持三类后端：通过 agent-bridge 本地守护进程桥接 Codex、Claude Code、pi、Gemini CLI、dsh、ZCode；直连 opencode、Hermes、OpenSquilla 自托管智能体；以及任意 OpenAI/Anthropic 协议兼容的聊天端点。视频生成带可点击时间戳的笔记，PDF 与 Office 在本机解析转换。API Key 存本地；扩展 MIT 开源，模型服务自备。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 附加网页/视频/PDF/Office 文档进入对话，本机解析表格、多栏与插图
- Agent Bridge 桥接 Codex、Claude Code、Gemini CLI 等本地智能体，面板内展示工具进度与审批卡
- 视频/播客生成带可点击 [mm:ss] 时间戳的笔记，长视频转写后台续跑
- 支持任意 OpenAI Chat Completions / Responses / Anthropic Messages 兼容端点

## 适用场景

- 读长文章或论文时在侧边栏直接提问、总结与翻译
- 看 YouTube/Bilibili 视频时生成可跳转时间戳的笔记
- 接入已有本地 agent（Codex/Claude Code 等）让 AI 在浏览网页时执行任务
- 自配 API Key 连接多个 LLM 服务商切换使用

## 场景标签

`AI 助手` `文档问答` · 领域:对话与助手

## 证据(README 行号)

> L15: browsa 是一个 Chrome / Edge 侧边栏扩展：把正在看的文章、视频、PDF 带进对话，让**你自己的 AI** 在旁边帮你读懂。不用复制粘贴，也不用离开页面。通过 Agent Bridge 接入 **Codex /
> L99: - **Agent Provider（智能体）**——完整的智能体后端，在服务端执行工具（bash、文件操作、联网搜索……）。AI 真的能*做事*。
> L235: 任何支持 OpenAI **Chat Completions**（`/v1/chat/completions`）、OpenAI **Responses**（`/v1/responses`）或 **Anthropic Messag

## 星数曲线

```mermaid
xychart-beta
    title "xiaohuzai/browsa 星数(近 4 点)"
    x-axis ["2026-12-04", "2026-12-28", "2026-12-30", "2027-01-02"]
    y-axis "stars" 15 --> 20
    line [16, 17, 19, 19]
```

2026-12-04 16 → 2027-01-02 19（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-29 · 置信度 mid · 依据 README sha `9ea6a9f7f582` · [字段定义](../../DATASET.md)*
