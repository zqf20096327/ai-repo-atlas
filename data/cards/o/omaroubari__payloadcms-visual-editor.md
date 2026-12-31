# omaroubari/payloadcms-visual-editor

⭐ 24 · TypeScript · 推送 2026-12-23 · [GitHub](https://github.com/omaroubari/payloadcms-visual-editor) · 个人维护

**让内容编辑者在页面原位编辑 Payload CMS 内容并标注反馈的插件**

Payload CMS 插件，消除前端与后台面板之间的往返：编辑者在页面预览中直接点击编辑 text、textarea 与 Lexical 富文本字段，经工具栏保存草稿或发布；对代码中的布局与样式切换到 Annotate 模式放置编号标记，可将标注复制为 Markdown（MCP 与 webhook 标注为 coming soon）。插件通过 contentSourceMap 在读取时为字段生成可序列化路径元数据，写入前剥离元数据，变更端点独立校验路径。要求 Payload ^3.82.1、React 19、同源的 Next.js 前端。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | — |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 页面上原位编辑 Payload 字段（text/textarea/Lexical 富文本），支持草稿与发布
- Annotate 模式在任意页面元素放置编号标注，可导出 Markdown
- 开发模式下标注携带 React 组件路径
- 提供 skill 包供编码 agent 自动完成安装与内容接入

## 适用场景

- 内容编辑者直接在真实页面上改文案并保存草稿/发布
- 设计评审时对代码实现的元素留标注并导出 Markdown 反馈
- 按 Payload collection 粒度启停编辑能力

## 场景标签

 · 领域:内容管理/开发工具

## 证据(README 行号)

> L5: Edit CMS content directly on your live pages. Annotate everything else.
> L34: - Payload CMS `^3.82.1` and React 19
> L44: Install the package, then paste this prompt into your coding agent. It sets up the plugin on a new site, and connec

## 星数曲线

```mermaid
xychart-beta
    title "omaroubari/payloadcms-visual-editor 星数(近 8 点)"
    x-axis ["2026-12-02", "2026-12-10", "2026-12-15", "2026-12-18", "2026-12-19", "2026-12-25", "2026-12-30", "2026-12-31"]
    y-axis "stars" 17 --> 25
    line [18, 19, 20, 21, 22, 23, 24, 24]
```

2026-12-02 18 → 2026-12-31 24（+6）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-25 · 置信度 high · 依据 README sha `219245d73796` · [字段定义](../../DATASET.md)*
