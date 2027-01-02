# yeyimilk/open-interview

⭐ 11 · Python · 推送 2026-05-09 · [GitHub](https://github.com/yeyimilk/open-interview) · 个人维护

**自托管多用户 AI 模拟面试助手，基于你自己的代码与简历**

自托管的面试准备系统：上传项目 zip 与简历后，LangGraph agent 以只读工具（list_dir/read_file/grep/tree）浏览仓库生成有代码引用的回答；面试官模式按简历声明与项目证据出题，逐轮评估并输出优势/弱项 rubric。三层记忆（工作/情景/长期向量库）跨会话保留弱点。BYO 模型网关经 OpenAI 兼容逻辑模型名路由到多家 provider，支持逐用户覆盖；含语音练习、WhatsApp 插件、RAG 检索边界与知识库管理。Apache 2.0，license 文件待补。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `none` | — |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- LangGraph mentor 读仓库生成带文件引用的回答
- 三层记忆（工作/情景/长期）跨会话保留弱点与偏好
- OpenAI 兼容网关逻辑模型路由，逐用户逐角色覆盖
- 语音练习：Whisper 转写 + OpenAI Realtime 实时模式 + 声纹验证

## 适用场景

- 围绕自己的真实项目做模拟面试练习
- 简历声明与代码证据核对，准备追问
- 通过 WhatsApp 在手机上与面试 agent 对话

## 场景标签

`RAG` `语音 Agent` · 领域:对话与助手

## 证据(README 行号)

> L3: **Self-hosted, multi-user interview prep grounded in *your* code.**
> L5: Upload a project + resume → get a personalized mentor and interviewer that
> L31: - 📂 **Reads your repo.** A LangGraph mentor browses files, runs `grep`, and

## 星数曲线

```mermaid
xychart-beta
    title "yeyimilk/open-interview 星数(近 3 点)"
    x-axis ["2026-12-10", "2027-01-01", "2027-01-02"]
    y-axis "stars" 9 --> 12
    line [10, 11, 11]
```

2026-12-10 10 → 2027-01-02 11（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-10 · 置信度 mid · 依据 README sha `5192b489acf8` · [字段定义](../../DATASET.md)*
