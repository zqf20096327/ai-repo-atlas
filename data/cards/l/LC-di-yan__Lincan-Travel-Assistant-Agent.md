# LC-di-yan/Lincan-Travel-Assistant-Agent

⭐ 17 · Python · 推送 2026-12-25 · [GitHub](https://github.com/LC-di-yan/Lincan-Travel-Assistant-Agent) · [官网](https://lc-di-yan.github.io/Lincan-Travel-Assistant-Agent/) · 个人维护 · 中文 README

**面向差旅用户的对话式行程生成与对比的多智能体系统**

基于 AgentScope、FastAPI 与 React 19 构建的差旅助手：将差旅需求拆解为查交通、住宿、天气等任务，由 10 个技能智能体编排执行，输出可比较的候选行程方案并保存到个人中心。采用两层记忆与按会话隔离的聊天上下文，集成 Milvus 检索知识库（RAG），并具备模型通道容灾。仓库提供前后端完整代码、RAG 离线索引构建脚本、81 条测试与 Playwright 浏览器验收说明。数据默认存本地 JSON，知识库为虚构样文，不做真实预订。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `none` | — |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 10 个技能智能体负责意图识别、任务编排与专业技能
- 两层记忆与按会话隔离的聊天/行程/账本/偏好存储
- Milvus RAG 知识库检索，附离线索引构建脚本
- 模型通道容灾机制；81 条测试全绿

## 适用场景

- 一句话生成可执行的差旅行程并对比方案
- 按会话管理聊天记录、行程版本与费用账本
- 基于自有文本重建差旅知识库检索索引

## 场景标签

`多智能体` `RAG` `聊天机器人` · 领域:Agent 开发

## 证据(README 行号)

> L3: ALIGO 将差旅需求拆成可追踪的任务：查交通、住宿和天气，比较候选行程，再把选中的方案保存到个人中心。聊天按会话分开，同一浏览器身份下的会话共用行程、账本和偏好。
> L38: 将 `.env.example` 复制为 `.env`，填写你自己的 `ALIGO_API_KEY`、`ALIGO_BASE_URL` 和 `ALIGO_MODEL_NAME`。天气、地图和语音使用各自的可选配置。不要提交真实 `
> L53: |`agents/`、`.claude/skills/`|意图识别、任务编排和专业技能|

## 星数曲线

```mermaid
xychart-beta
    title "LC-di-yan/Lincan-Travel-Assistant-Agent 星数(近 2 点)"
    x-axis ["2026-11-29", "2026-12-28"]
    y-axis "stars" 16 --> 18
    line [17, 17]
```

2026-11-29 17 → 2026-12-28 17（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 high · 依据 README sha `840bbe9b40f8` · [字段定义](../../DATASET.md)*
