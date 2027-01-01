# michael-borck/study-buddy

⭐ 24 · TypeScript · MIT · 推送 2026-11-21 · [GitHub](https://github.com/michael-borck/study-buddy) · 个人维护

**学生用的本地离线 AI 私人家教应用**

基于 Electron + Next.js 的桌面 AI 家教应用，全部运行在用户本机：输入主题与教育水平后，通过 DuckDuckGo 搜索网络来源并读取内容，以轻量 RAG 流水线基于该材料进行测验式对话教学，也支持粘贴自己的讲义笔记。无持久知识库、无向量存储，每次会话重新开始。默认经 Ollama 本地运行模型，无需账号与 API key；也可在设置中接入 OpenAI、Anthropic、Google、Groq、Together AI 等云服务商。提供 Windows/macOS/Linux 安装包。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 本地运行（Ollama），无需账号、API key 与联网，数据不出本机
- 每会话全新的轻量 RAG 流水线：搜索来源→读取→按所选教育水平教学
- 支持粘贴自有笔记作为教学材料
- 多搜索后端（DuckDuckGo 默认，Brave/Serper/SearXNG）自动回退

## 适用场景

- 想私下理解一个课程主题并做测验式对话练习
- 在无网或注重隐私的环境下使用 AI 家教
- 让 AI 基于自己的讲义和教材片段进行讲解

## 场景标签

`RAG` `文档问答` · 领域:知识与检索

## 证据(README 行号)

> L7: > An open-source AI personal tutor that runs entirely on your computer. Private by design. Bring your own model.
> L29: Study Buddy is a simple grounded tutor — a lightweight RAG (retrieval-augmented generation) pipeline that runs fres
> L19: **You own the whole stack.** The app runs on your laptop. The AI runs on your laptop (via Ollama). Your questions, 

## 星数曲线

```mermaid
xychart-beta
    title "michael-borck/study-buddy 星数(近 3 点)"
    x-axis ["2026-12-03", "2026-12-30", "2027-01-01"]
    y-axis "stars" 22 --> 25
    line [23, 24, 24]
```

2026-12-03 23 → 2027-01-01 24（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-20 · 置信度 high · 依据 README sha `6cc7a7a5cba3` · [字段定义](../../DATASET.md)*
