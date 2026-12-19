# darek-margas/ai-on-the-line

⭐ 3 · Python · AGPL-3.0 · 推送 2026-12-13 · [GitHub](https://github.com/darek-margas/ai-on-the-line) · 个人维护

**自托管语音代理：替你打电话问事、代接并甄别来电**

基于 SIP 电话系统（Asterisk/FreePBX）运行的对话代理 Jenny：给定目标后自动拨号、穿越语音菜单与等待音乐、向接听者提问并生成通话报告；同时可代接来电，用连续提问拖住推销人员，并通过 campaign 机制跟踪多天多通电话、将回电答案关联回原任务。语音链路使用 Whisper 与 Piper，对话推理由 Claude 经 MCP 驱动。要求用户已有或愿意搭建自己的电话系统、SIP 中继与 Docker 主机，首次通话前预计需要一个周末的搭建。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `viral` | AGPL-3.0 |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 外呼：穿越按键菜单与等待音乐，实时与真人对话并回报结果
- 代接（Purgatory）：甄别陌生来电、记录留言并消耗推销时间
- campaign：跨多天多通电话跟踪任务，自动匹配回电并等待用户批准回拨
- 回电匹配：即使来电号码不一致也能按企业名与语境关联到原通话

## 适用场景

- 让代理打电话向多家商户询价并汇总对比报告
- 拦截推销与可疑来电，避免浪费时间并留档
- 查网站查不到的信息，如船舶检修状态等需打电话确认的事
- 复杂任务拆成多通电话、持续跟进到拿到答案

## 场景标签

`语音 Agent` `语音合成` `语音识别` · 领域:对话与助手

## 证据(README 行号)

> L5: The agent is called Jenny, after its voice. Jenny is a conversation agent: she is given a goal, some questions and a
> L21: So Claude does the thinking around the call: it finds the numbers, writes a brief for each call, and afterwards rea
> L89: The state lives in the server, not in a chat. Claude and ChatGPT are both connected to it and have both worked on t

## 星数曲线

```mermaid
xychart-beta
    title "darek-margas/ai-on-the-line 星数(近 2 点)"
    x-axis ["2026-12-13", "2026-12-19"]
    y-axis "stars" 2 --> 4
    line [3, 3]
```

2026-12-13 3 → 2026-12-19 3（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-13 · 置信度 high · 依据 README sha `66bd199fb629` · [字段定义](../../DATASET.md)*
