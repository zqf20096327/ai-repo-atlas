# diqierjia/StrataGate-AgentMemory

⭐ 122 · TypeScript · MIT · 推送 2026-12-03 · [GitHub](https://github.com/diqierjia/StrataGate-AgentMemory) · 个人维护 · 中文 README

**为 DeepSeek Harness 提供跨会话分层记忆的插件**

StrataGate 是 DeepSeek Harness 的跨会话记忆插件：对话按每 6 轮封存为 Block 并保留 L0–L5 六级视图，旧对话默认精简、原文可展开；每日 Markdown 笔记记录进度与下一步并默认载入最近三天；重要事实抽取为带来源链接的 Event，组织成 Topic 目录，可选知识图谱、向量检索与重排。回答前做证据充分性检查，仅实际用于最终答案的 Event 更新权重。通过 dsh plugin 命令安装，MIT 许可。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 对话记忆 Block 六级视图（L0–L5），旧对话精简且原文可展开
- 长期 Event 携来源链接，配 Topic 目录与可选知识图谱
- 证据门控：回答前校验证据充分性，不足则继续检索或声明不确定
- 仅最终答案实际使用的 Event 增加采用计数并减缓衰减

## 适用场景

- 让 agent 在新会话中恢复此前工作进度与待办
- 跨会话查找历史决策、偏好与变更及其原始出处
- 压缩 agent 长对话的默认上下文占用并按需展开细节

## 场景标签

`Agent 记忆` · 领域:Agent 开发

## 证据(README 行号)

> L9: StrataGate is a cross-session memory plugin for DeepSeek Harness. Daily notes help resume recent work, layered conve
> L47: ## Quick start: DeepSeek Harness

## 星数曲线

```mermaid
xychart-beta
    title "diqierjia/StrataGate-AgentMemory 星数(近 11 点)"
    x-axis ["2026-11-08", "2026-11-11", "2026-11-13", "2026-11-14", "2026-11-15", "2026-11-16", "2026-11-23", "2026-11-26", "2026-11-28", "2026-12-03", "2026-12-04"]
    y-axis "stars" 114 --> 125
    line [116, 115, 116, 117, 118, 119, 120, 123, 124, 122, 122]
```

2026-11-08 116 → 2026-12-04 122（+6）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-29 · 置信度 high · 依据 README sha `eb07857cb4cb` · [字段定义](../../DATASET.md)*
