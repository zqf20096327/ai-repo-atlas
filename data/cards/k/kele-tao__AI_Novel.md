# kele-tao/AI_Novel

⭐ 262 · Python · Apache-2.0 · 推送 2026-12-23 · [GitHub](https://github.com/kele-tao/AI_Novel) · 个人维护 · 中文 README

**给创作者的长篇小说生成工作台：规划、写作、审校、回滚一体化**

基于 Flask 的本地 Web 应用（SQLite 存储），接收一个故事前提后生成全书分层大纲（书→卷→章→节拍），维护结构化故事圣经（角色、伏笔账本等）以保持长篇一致性，逐章生成并进行确定性检查与 LLM 风格审校，每次生成保存为不可变版本支持 diff 与回滚，任务经持久化队列断点恢复，SSE 实时推送事件。默认以 mock 模式离线演示，配置 OpenAI 兼容端点即可接入真实模型。认证、计费、内容审核、PDF 导出、向量检索均未实现。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 故事圣经与伏笔账本结构化存于 SQLite，每章增量更新并带字段锁定与冲突报告
- 分层规划：章节记录所依据的大纲版本，计划修改会标记受影响章节为过期
- 每次生成/重写/手动保存均为不可变版本，支持 diff 与回滚
- OpenAI 兼容端点接入（DeepSeek/Zhipu/Qwen/Ollama/vLLM），按用途分路由与自动降级

## 适用场景

- 从前提出发让 AI 规划并逐章生成整本长篇小说
- 管理长篇中的人物设定与伏笔一致性
- 审阅 AI 章节评分与问题清单后回滚或重写
- 导出章节 md/txt/docx 或整项目 zip 分享

## 场景标签

`AI 写作` · 领域:内容生成

## 证据(README 行号)

> L3: **A long-form novel writing workbench.** Give it a premise; it plans the whole book,
> L54: |Story bible|Characters, locations, items, organisations, world rules, relations, timeline events and a **foreshado
> L32: The app boots in **mock mode**: a deterministic local model produces believable

## 星数曲线

```mermaid
xychart-beta
    title "kele-tao/AI_Novel 星数(近 3 点)"
    x-axis ["2026-12-24", "2026-12-27", "2027-01-02"]
    y-axis "stars" 260 --> 263
    line [262, 261, 261]
```

2026-12-24 262 → 2027-01-02 261（-1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-24 · 置信度 high · 依据 README sha `4799c1c684c9` · [字段定义](../../DATASET.md)*
