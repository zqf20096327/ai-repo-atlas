# georgekobaidze/neuralhats

⭐ 10 · TypeScript · MIT · 推送 2026-06-19 · [GitHub](https://github.com/georgekobaidze/neuralhats) · 个人维护

**六个 AI 角色按六顶思考帽框架进行结构化辩论的本地应用**

基于 Edward de Bono 六顶思考帽方法的辩论应用：六个独立人格（白/黑/绿/红/黄/蓝）各自对应一个带专属 Modelfile 的 Gemma 4 模型，按固定顺序最多进行 5 轮辩论，蓝帽在每轮后输出 CONTINUE/STOP 决定是否结束，最后由专属 Facilitator 模型生成含最终建议的结构化报告并支持 PDF 导出。用户可旁观或亲自扮演其中一顶帽子；三种场景（董事会/工作坊/研究实验室）改变人格语气。前端 React、后端 FastAPI，经 SSE 流式输出，辩论记录存于本地 SQLite。全部推理经 Ollama 在本地运行，无需 API key，无云依赖。桌面优先界面最低 768px 宽度。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | `cpu-ok` | |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 每顶帽子是独立 Ollama 模型（7 个自定义 Modelfile：6 帽 + 1 报告综合）
- 蓝帽每轮评估并决定 CONTINUE/STOP，最多 5 轮
- Facilitator 模型生成结构化报告与最终建议，支持 PDF 导出
- SSE 实时流式输出，辩论历史持久化到本地 SQLite

## 适用场景

- 让多个 AI 视角对一个决策话题做结构化辩论
- 自己扮演其中一顶帽子参与讨论
- 获得一份带各方论点与最终建议的辩论报告

## 场景标签

`聊天机器人` `多智能体` · 领域:Agent 开发

## 证据(README 行号)

> L19: **NeuralHats** brings Edward de Bono's legendary Six Thinking Hats framework to life through AI. Instead of reading
> L125: - **Local-first:** all inference runs on the user's machine via Ollama. No API keys, no cloud dependencies, no dat
> L32: Debates run for up to **5 rounds**, with the Blue Hat deciding after each round whether the discussion should conti

## 星数曲线

```mermaid
xychart-beta
    title "georgekobaidze/neuralhats 星数(近 2 点)"
    x-axis ["2026-12-24", "2026-12-25"]
    y-axis "stars" 9 --> 11
    line [10, 10]
```

2026-12-24 10 → 2026-12-25 10（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-24 · 置信度 high · 依据 README sha `4b6bb5b7acbe` · [字段定义](../../DATASET.md)*
