# ailsonjrf/olho-clinico

⭐ 19 · JavaScript · MIT · 推送 2026-12-29 · [GitHub](https://github.com/ailsonjrf/olho-clinico) · [官网](https://ailsonjrf.github.io/olho-clinico/) · 个人维护

**给开发者的页面 UI 标注与改进预览按钮，生成给 AI 的修改请求**

以脚本形式嵌入网页的开发辅助工具：运行时在页面各区域叠加名称标注（X-Ray 模式，可识别 Navbar 到 Footer 等 29 种部件，支持模糊描述查询），自动测量并指出可读性、对比度、间距、触控区域等问题，点击可在本站预览改进效果。不修改文件、不上传数据，改进只以预览存在；它将问题描述整理成提示文本，由用户粘贴到自己的 AI 编程工具执行修改。纯 HTML 用一行 script 引入，React/Next.js/Vue 提供指南示例，无需服务器与依赖。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- X-Ray 模式在页面每个部件上标注名称与解释
- 自动检测 8 类问题并就地预览改进效果，刷新即还原
- 生成可直接粘贴给 AI 的改进请求文本
- 无依赖单文件脚本，页面数据不外发

## 适用场景

- 开发时不知道某块 UI 该叫什么，想准确描述给 AI
- 想在改代码前先看设计改进的预览效果
- 检查按钮触控区域、文本对比度、卡片间距等问题

## 场景标签

`代码审查` · 领域:编码与开发

## 证据(README 行号)

> L67: - **Não usa IA por dentro.** Ele mede a página. Quem faz a mudança é a IA que você já usa.
> L19: O Olho Clínico é um botão que fica no canto do seu projeto enquanto você trabalha. Ele ensina o nome certo, aponta 

## 星数曲线

```mermaid
xychart-beta
    title "ailsonjrf/olho-clinico 星数(近 4 点)"
    x-axis ["2026-12-30", "2026-12-31", "2027-01-01", "2027-01-02"]
    y-axis "stars" 6 --> 20
    line [7, 16, 19, 19]
```

2026-12-30 7 → 2027-01-02 19（+12）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-30 · 置信度 high · 依据 README sha `baf5887e809d` · [字段定义](../../DATASET.md)*
