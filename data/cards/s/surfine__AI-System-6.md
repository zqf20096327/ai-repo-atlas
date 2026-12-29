# surfine/AI-System-6

⭐ 12 · TypeScript · MIT · 推送 2026-12-04 · [GitHub](https://github.com/surfine/AI-System-6) · [官网](https://system6.aaronlau.me) · 个人维护 · 中文 README

**本地优先的 System 6 风格写作桌面：AI 产出仅作候选**

以 1988 Macintosh System 6 界面呈现的本地优先写作应用：写作流程从问题清单到大纲、分节草稿、成稿、审阅，每句保留来源引用，模型输出仅为候选、经用户接受才进入稿件。桌面在浏览器中运行，服务器无状态，项目状态存于 IndexedDB 并可导出。支持十二种外观，内置表格、幻灯片、场景编辑等工具与多个可运行游戏；启动载荷受两张软盘字节数预算约束，并有自动验证门检查文档与行为一致性。Node 24+ 从源码运行，另有签名的 Mac beta 安装包。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 写作路线完整保留问题→大纲→草稿→成稿的来源引用链
- 模型输出仅为候选，用户接受后进入稿件；每次模型运行生成 receipt
- 支持 LM Studio/Ollama/DeepSeek/自定义端点，无模型时桌面仍可用
- 启动载荷受两张 1.44MB 软盘预算约束并有 npm run verify:floppy 门禁

## 适用场景

- 在本地环境中进行带来源追踪的长文写作
- 按喜欢的复古 Mac 界面风格切换十二种外观使用桌面工具
- 接入 LM Studio 或 Ollama 的本地模型辅助写作
- 向学生或读者演示 AI 辅助写作的候选-接受流程

## 场景标签

`AI 写作` · 领域:内容生成

## 证据(README 行号)

> L5: **A local-first writing desk where the AI never becomes your voice.**
> L71: Your raw questions stay yours. The route from question to outline to section drafts to manuscript keeps every sourc
> L152: ## Bring your own model

## 星数曲线

```mermaid
xychart-beta
    title "surfine/AI-System-6 星数(近 4 点)"
    x-axis ["2026-12-03", "2026-12-05", "2026-12-10", "2026-12-29"]
    y-axis "stars" 9 --> 13
    line [10, 11, 12, 12]
```

2026-12-03 10 → 2026-12-29 12（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-29 · 置信度 high · 依据 README sha `f9e3c53b74bf` · [字段定义](../../DATASET.md)*
