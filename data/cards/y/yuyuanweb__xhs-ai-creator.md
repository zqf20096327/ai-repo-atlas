# yuyuanweb/xhs-ai-creator

⭐ 43 · JavaScript · 推送 2026-12-10 · [GitHub](https://github.com/yuyuanweb/xhs-ai-creator) · 组织维护 · 中文 README

**面向开发者的 AI 小红书图文卡片创作工具教学项目**

以 TypeScript 全栈（NestJS + Prisma + React + MCP）实现的 AI 图文卡片工具：导入 Markdown 长文后由模型按固定 JSON 格式生成卡片初稿，编辑台在浏览器内真实测量每页高度并分页，修版 Agent 依据测量结果迭代修改并按打分回退，最终导出 3:4 PNG 图片组。项目同时提供 MCP 服务供 Codex、Claude、Cursor 等外部工具调用。README 定位为编程导航的教学项目，配套文字教程、简历写法与面试题解。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `none` | — |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 浏览器内真实测高分页，修版 Agent 按测量与打分结果迭代并回退
- MCP 服务支持 Codex、Claude、Cursor 调用导入、写稿、修版等工具
- 内置 5 套主题（手帐/暗夜/波普/瑞士/论文），仅切换 CSS 变量
- 浏览器内导出 2160×2880 PNG 并打包 ZIP，含裁切检查

## 适用场景

- 把几千字的教程或测评长文转成可发布的小红书图片卡片
- 学习 AI 结构化输出、测高驱动 Agent 与 MCP 服务的全栈实践
- 通过 MCP 让外部 AI 工具直接读写卡片稿件

## 场景标签

`教程课程` `AI 写作` · 领域:内容生成

## 证据(README 行号)

> L9: 这是一套以 **AI 内容生产和浏览器排版引擎** 为核心的全栈项目教程，基于 TypeScript 全栈（NestJS + Prisma + React + MCP）。你只需要导入一篇 Markdown 长文，AI 就会写出卡片初
> L69: - 如何用 OpenAI 兼容协议接入 AI 模型，用结构化输出拿到可以直接渲染的 JSON？

## 星数曲线

```mermaid
xychart-beta
    title "yuyuanweb/xhs-ai-creator 星数(近 9 点)"
    x-axis ["2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20"]
    y-axis "stars" 16 --> 45
    line [18, 22, 24, 25, 28, 30, 41, 43, 43]
```

2026-12-12 18 → 2026-12-20 43（+25）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-11 · 置信度 high · 依据 README sha `941396411ab7` · [字段定义](../../DATASET.md)*
