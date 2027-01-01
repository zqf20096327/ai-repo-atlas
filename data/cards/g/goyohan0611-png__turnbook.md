# goyohan0611-png/turnbook

⭐ 18 · Python · Apache-2.0 · 推送 2026-12-16 · [GitHub](https://github.com/goyohan0611-png/turnbook) · 个人维护

**把编码 AI 对话与项目记录本地收集并带出处检索的工具**

个人研究/作品集项目：后台收集器读取受支持的编码工具（如 Claude Code）的本地对话记录，写入带时间与项目范围的 SQLite；检索用关键词加 EmbeddingGemma Q4 语义混合搜索，可选安装的'사서'（librarian）用 PyTorch 微调的多语 MiniLM 交叉编码器以 INT8 ONNX 在 CPU 上重排。检索结果通过 MCP 以 brain_context 附时间与出处传给 AI，brain_recall 可回看原始对话。README 记录了检索漏检追踪、嵌入模型对比（LoCoMo 582 题）、重排模型训练与 LongMemEval_S 500 题回答评估。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 关键词 + EmbeddingGemma Q4 语义混合检索，本地 SQLite 存储
- 可选 MiniLM INT8 交叉编码器 CPU 重排（资源限制 300MB，超时回退原排序）
- 通过 MCP 提供 brain_context（带出处）与 brain_recall（原始对话回看）
- README 附 LoCoMo/LongMemEval 评估数据与本地复现脚本

## 适用场景

- 找回以前和编码 AI 讨论过的决策原因与上下文
- 把过去对话中带出处的片段提供给当前 AI 会话
- 本地复现其嵌入模型与重排模型的评估实验

## 场景标签

`Agent 记忆` `语义搜索` `RAG` `微调` · 领域:Agent 开发

## 证据(README 行号)

> L19: 1. 백그라운드 수집기가 지원하는 코딩 도구의 로컬 대화 기록에서 새 메시지를 읽고, 시간과 프로젝트 범위를 붙여 SQLite에 기록한다.
> L22: 4. `brain_context`는 발췌에 시각과 출처를 붙여 MCP로 AI에 넘긴다. `brain_recall`로 원래 대화와 주변 메시지를 다시 열 수 있다.
> L5: 코딩 AI를 쓰면서 프로젝트나 대화를 옮길 때마다 같은 작업 규칙을 설명하고, 지난 결정의 이유를 찾으려고 예전 대화를 뒤지는 일이 반복됐다. 턴북은 그 기록을 내 컴퓨터에 모으고, 다음 대화에서 필요한 부분

## 星数曲线

```mermaid
xychart-beta
    title "goyohan0611-png/turnbook 星数(近 4 点)"
    x-axis ["2026-12-03", "2026-12-16", "2026-12-30", "2027-01-01"]
    y-axis "stars" 15 --> 19
    line [16, 17, 18, 18]
```

2026-12-03 16 → 2027-01-01 18（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 high · 依据 README sha `6aa15a907a2e` · [字段定义](../../DATASET.md)*
