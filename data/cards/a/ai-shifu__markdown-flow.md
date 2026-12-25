# ai-shifu/markdown-flow

⭐ 86 · JavaScript · CC0-1.0 · 推送 2026-10-30 · [GitHub](https://github.com/ai-shifu/markdown-flow) · [官网](https://markdownflow.ai/) · 组织维护

**AI 个性化交互文档格式：为 AI 写提示而非为读者写内容**

MarkdownFlow 是对标准 Markdown 的扩展，作者撰写提示词而非静态内容，由 AI agent 将其转换为随用户选择、偏好与上下文变化而个性化生成的页面。语法在完全兼容 Markdown 基础上新增三类机制：交互元素（按钮/输入收集用户选择）、保留内容（===…=== 保证处理中含义不变）、记忆（{{…}} 跨提示复用问答）。仓库本身为核心文档（主页/文档/Playground），生态含 React/remark/markdown-it 前端库与 Python/Go 后端实现，多按 MIT 许可，两个组件标注 Coming soon。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `viral` | CC0-1.0 |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 完全兼容标准 Markdown，新增交互元素/保留内容/记忆三类扩展语法
- 交互元素 ?[选项] 收集用户选择，后续提示可引用先前回答
- 记忆 {{问题}} 存储问答并作为后续提示上下文
- 生态含 React/TypeScript 前端库与 Python/Go 后端转换库

## 适用场景

- 生成随学生水平自适应的个性化学习材料
- 根据读者专业程度调整术语的文章创作
- 基于兴趣从不同角度展开的新闻报道
- 选择影响剧情走向的互动叙事

## 场景标签

`提示工程` `AI 写作` · 领域:Agent 开发

## 证据(README 行号)

> L5: MarkdownFlow extends standard Markdown with AI to create personalized, interactive pages. Instead of writing static 
> L49: ### 1. Interactive Elements: `?[Option1 | Option2]`

## 星数曲线

```mermaid
xychart-beta
    title "ai-shifu/markdown-flow 星数(近 4 点)"
    x-axis ["2026-11-26", "2026-12-04", "2026-12-16", "2026-12-25"]
    y-axis "stars" 85 --> 88
    line [86, 87, 86, 86]
```

2026-11-26 86 → 2026-12-25 86（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-28 · 置信度 high · 依据 README sha `0b17429410ee` · [字段定义](../../DATASET.md)*
