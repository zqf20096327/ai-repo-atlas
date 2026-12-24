# omaroubari/payloadcms-visual-editor

⭐ 22 · TypeScript · 推送 2026-12-23 · [GitHub](https://github.com/omaroubari/payloadcms-visual-editor) · 个人维护

**Payload CMS 内联编辑插件：在页面直接改内容、标注反馈**

面向 Payload CMS 的插件，消除前端与后台之间的往返切换：内容编辑者可在真实页面预览中直接编辑 text、textarea 和 Lexical 富文本字段，从工具栏保存草稿或发布；对布局、样式等代码内元素则通过标注模式放置编号标记并导出为 Markdown 反馈。通过 npm 安装，要求 Payload ^3.82.1、React 19 与读取 Local API 的 Next.js 前端。提供可复制的编码 Agent 提示词与 Agent skill 文件用于辅助配置，MCP 与 webhook 支持标注为即将推出。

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

- 页面内联编辑 Payload 字段并支持草稿保存/发布
- 标注模式输出 Markdown 反馈，开发模式下标注 React 组件路径
- 通过 contentSourceMap 元数据定位字段路径，写入前剥离元数据
- 提供编码 Agent 提示词与 skill 文件辅助初始化配置

## 适用场景

- 内容编辑者在真实页面上直接修改 CMS 文本并发布
- 设计评审时对页面元素添加标注并复制为 Markdown 反馈
- 对存在于代码而非 CMS 中的组件记录视觉反馈

## 场景标签

 · 领域:内容管理/开发工具

## 证据(README 行号)

> L7: **Payload Visual Editor** eliminates the round-trip between your frontend and the admin panel. Content editors click
> L44: Install the package, then paste this prompt into your coding agent. It sets up the plugin on a new site, and connec
> L34: - Payload CMS `^3.82.1` and React 19

## 星数曲线

```mermaid
xychart-beta
    title "omaroubari/payloadcms-visual-editor 星数(近 6 点)"
    x-axis ["2026-11-25", "2026-12-10", "2026-12-15", "2026-12-18", "2026-12-19", "2026-12-24"]
    y-axis "stars" 17 --> 23
    line [18, 19, 20, 21, 22, 22]
```

2026-11-25 18 → 2026-12-24 22（+4）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-20 · 置信度 high · 依据 README sha `7854877914ca` · [字段定义](../../DATASET.md)*
