# zmy15/interview-agent

⭐ 14 · Python · MIT · 推送 2026-11-20 · [GitHub](https://github.com/zmy15/interview-agent) · 个人维护 · 中文 README

**面向求职者的 AI 模拟面试平台，支持 RAG 与双模式对话**

基于 FastAPI + React 的模拟面试平台，提供「你是面试官」与「你是求职者」两种模式：求职者模式按岗位 JD 与简历出题，支持时长推算、候选人分级、面试轮次设置，结束后生成多维度评估报告；面试官模式由 AI 结合 JD、简历与知识库作答。集成 RAG 向量知识库（FAISS 检索）、DuckDuckGo 联网搜索与编程题库。提供本地脚本、Windows 独立窗口、Docker Compose、单容器四种启动方式；语音 STT/TTS 功能默认关闭需手动开启，截图答题、系统音频捕获为 Windows 专属。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 双模式对话：AI 扮演面试官或求职者，SSE 流式输出
- RAG 向量知识库支持上传 PDF/Word/代码/压缩包，FAISS 检索
- 面试报告多维度评估：技术能力/沟通表达/综合素质
- 前缀缓存友好的上下文组织与 tiktoken 智能裁剪

## 适用场景

- 面试前按目标岗位 JD 模拟技术面与 HR 面
- 上传简历与项目代码构建知识库，让 AI 回答贴合个人背景
- 通过多维度评估报告定位技术薄弱项
- 练习向 AI 求职者提问，验证候选人口径

## 场景标签

`RAG` `文档问答` `AI 助手` · 领域:对话与助手

## 证据(README 行号)

> L20: Interview Agent 是一个基于大语言模型的 **AI 模拟面试平台**。它把「准备面试」这件事拆成两个可自由切换的视角，并结合 RAG 向量知识库与联网搜索，让每一轮对话都带上岗位 JD、简历与知识库的上下文。
> L27: |🧑 **你是求职者**（`candidate`）|AI 扮演面试官向你提问。系统按 JD 与简历出题，支持设置时长、推算题量、追踪进度，结束后生成多维度评估报告|
> L68: |DeepSeek API Key|platform.deepseek.com|

## 星数曲线

```mermaid
xychart-beta
    title "zmy15/interview-agent 星数(近 2 点)"
    x-axis ["2026-12-02", "2026-12-31"]
    y-axis "stars" 13 --> 15
    line [14, 14]
```

2026-12-02 14 → 2026-12-31 14（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-29 · 置信度 mid · 依据 README sha `cc6425d4d1a3` · [字段定义](../../DATASET.md)*
