# a2sys-ai/jevfetch

⭐ 57 · Python · MIT · 推送 2026-11-29 · [GitHub](https://github.com/a2sys-ai/jevfetch) · 组织维护

**给编码 agent 的网页读取工具：返回与问题相关的原文段落**

jevfetch 面向 Claude Code、Codex 等编码 agent，解决整页抓取占用上下文的问题：抓取网页后分块，用 TypeSafe 的 Jev 判断模型逐块判定是否回答问题，返回命中的原文块并附标题路径。README 提供 Claude Code 上的对比基准数据（用时、成本、事实核验数），并说明安装与权限配置。限制：不处理 PDF 等二进制文件的段落选取，不做整页摘要；需要 TypeSafe API key，页面文本与问题会发送至 TypeSafe API。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 分块+Jev 判定模型过滤，返回逐字原文与标题路径
- 以 skills CLI 安装进 Claude Code、Codex 等多种编码 agent
- 四种状态输出（filtered/passthrough/no_match/empty）与退出码
- 可选 Chrome/Chromium 渲染 JavaScript 加载的页面

## 适用场景

- 在长文档页上让 agent 查找具体事实
- 减少 agent 读取网页的上下文消耗
- 替代整页抓取，直接获得可引用的原文段落

## 场景标签

`网页抓取` · 领域:效率与自动化

## 证据(README 行号)

> L3: **A web-page reader for coding agents such as Claude Code and Codex: it returns the parts of a page relevant to the 
> L24: jevfetch splits the page into blocks and asks TypeSafe's judgment model Jev whether each block answers the question
> L72: The jevfetch skill installs into Claude Code, Codex, and many other coding agents with the skills CLI. These steps 

## 星数曲线

```mermaid
xychart-beta
    title "a2sys-ai/jevfetch 星数(近 10 点)"
    x-axis ["2026-10-29", "2026-10-30", "2026-10-31", "2026-11-01", "2026-11-06", "2026-11-08", "2026-11-10", "2026-11-20", "2026-11-30", "2026-12-01"]
    y-axis "stars" 0 --> 62
    line [46, 49, 50, 51, 3, 53, 55, 56, 57, 57]
```

2026-10-29 46 → 2026-12-01 57（+11）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-30 · 置信度 high · 依据 README sha `09098a260f8d` · [字段定义](../../DATASET.md)*
