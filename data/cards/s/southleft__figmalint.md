# southleft/figmalint

⭐ 93 · TypeScript · ISC · 推送 2026-11-26 · [GitHub](https://github.com/southleft/figmalint) · [官网](https://southleft.com) · 组织维护

**Figma 设计系统合规审计插件，可选 AI 增强**

Figma 插件，对组件做设计系统规范、可访问性（WCAG 2.2 对比度/目标尺寸/焦点态）与 AI 交付质量审计，检测硬编码值、通用图层命名、缺失交互状态等，并提供面板内自动修复、卫生评分与实例文档表格。核心审计完全本地计算、无需 API key 或账号；接入 API key 后增加 AI 生成的组件描述、属性推荐与设计系统对话标签页。可从 Figma Community 安装，也可克隆仓库用 npm 构建后以开发模式导入。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | ISC |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 本地审计无需 API key，含/不含 key 结果一致
- WCAG 2.2 对比度、目标尺寸、焦点态等可访问性检查
- 自动修复：变量绑定、代码语法填写、图层重命名、批量修复
- 三种导出：Markdown 文档、AI Prompt 规范、JSON 数据

## 适用场景

- 审计设计系统组件是否符合规范与可访问性标准
- 团队无法申请 API key 时导出 AI Prompt 供既有工具使用
- 从 Figma 变量生成组件代码语法供代码侧对接
- 为开发者生成交付文档与实例覆盖表

## 场景标签

`代码生成` · 领域:编码与开发

## 证据(README 行号)

> L3: A Figma plugin that audits components for design system hygiene, accessibility and AI handoff, then helps you fix wh
> L13: The audit runs with no key and no account. The hygiene score, every accessibility and AI handoff check, variable an
> L15: Adding a key adds the AI-authored layer: generated component descriptions, recommended properties, and the Design S

## 星数曲线

```mermaid
xychart-beta
    title "southleft/figmalint 星数(近 9 点)"
    x-axis ["2026-11-24", "2026-11-26", "2026-11-28", "2026-12-02", "2026-12-03", "2026-12-07", "2026-12-13", "2026-12-18", "2026-12-23"]
    y-axis "stars" 80 --> 94
    line [81, 83, 84, 88, 89, 91, 92, 93, 93]
```

2026-11-24 81 → 2026-12-23 93（+12）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-29 · 置信度 high · 依据 README sha `d79c537b279b` · [字段定义](../../DATASET.md)*
