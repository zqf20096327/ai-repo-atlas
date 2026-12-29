# clivedsouza1010/rudra-js

⭐ 14 · TypeScript · MIT · 推送 2026-12-25 · [GitHub](https://github.com/clivedsouza1010/rudra-js) · [官网](https://rudrajs.com) · 个人维护

**给电商开发者：LLM 生成商品推荐块并对照目录校验渲染**

TypeScript 库（MIT），用于生成商品页动态推荐块。工作方式：传入追踪输入后，库将其发送给已配置的 LLM provider，模型只返回库定义的字段规格（不写 HTML、不含价格/名称/链接），库将规格对照商品目录校验，由 React 从目录取真实商品数据渲染。附带四项文案检查（价格/数字/无数字声明/行为描述）。无 provider 时由 core 自行构建相同输入的固定推荐块。不含 A/B 测试、行为学习或点击报表功能。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 模型只输出受控字段规格，商品数据始终来自商家目录
- 四项模型文案检查：价格模式、数字一致性、声明列表、无信号行为描述
- 提供 core/react/anthropic/openai/attested/a2ui 六个包
- 服务端渲染使推荐块进入首屏 HTML，爬虫可读

## 适用场景

- 为商品页生成个性化的推荐区块与文案
- 避免自研推荐 UI 时模型直接写 HTML 引发假价格
- 在 Next.js 应用中服务端渲染推荐内容

## 场景标签

`推荐系统` · 领域:学习与行业

## 证据(README 行号)

> L3: rudra-js is an open-source TypeScript library for generating dynamic product recommendations.
> L9: - rudra-js checks all of it against your catalog, then React renders it.
> L11: The point of all this is to stop the model from writing the HTML itself, since that can lead to fake prices or to p

## 星数曲线

```mermaid
xychart-beta
    title "clivedsouza1010/rudra-js 星数(近 2 点)"
    x-axis ["2026-11-30", "2026-12-29"]
    y-axis "stars" 13 --> 15
    line [14, 14]
```

2026-11-30 14 → 2026-12-29 14（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-29 · 置信度 high · 依据 README sha `3802dc4076a0` · [字段定义](../../DATASET.md)*
