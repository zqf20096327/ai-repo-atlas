# brainsaysno/mocko

⭐ 24 · TypeScript · 推送 2026-12-14 · [GitHub](https://github.com/brainsaysno/mocko) · 个人维护

**给 Web 开发者的测试数据生成与表单自动填充工具**

由数据生成器（受 faker.js 启发）发展为包含 Web 应用与浏览器扩展的工具链：用户保存固定值模板或定义数据结构，通过快捷键（Mac `Cmd+Shift+M`）在 Chrome/Firefox 中按字段 `id`/`name` 匹配填充表单，支持 `{{占位符}}` 运行时变量、从页面字段反向生成模板（From Inputs）、Web 应用与扩展间的实时同步、预览/复制/邮件导出。可选接入 OpenAI 将 prompt 转为结构化 JSON 或文本，需自行配置 API key 与 SMTP。本地运行需 pnpm 9、hosts 映射、Go 1.22+ 后端与 mkcert。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `none` | — |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 固定模板无需 API key 即可使用
- 浏览器扩展在 Chrome/Firefox 中按字段 id/name 自动填充
- 可选 AI 生成：prompt 转结构化 JSON 或文本
- Web 应用与扩展间实时同步模板

## 适用场景

- 反复测试注册/下单/工单表单时一键填入模板数据
- 用 From Inputs 把页面字段快速变成模板
- 用 prompt 生成如客户投诉之类的测试文本

## 场景标签

`浏览器自动化` · 领域:效率与自动化

## 证据(README 行号)

> L3: Mocko is a pre-agentic coding tool for generating and reusing test data.
> L12: - **AI generation.** Turn a prompt into structured JSON or prose, like a customer complaint.
> L62:  Optional: AI generation and email

## 星数曲线

```mermaid
xychart-beta
    title "brainsaysno/mocko 星数(近 2 点)"
    x-axis ["2026-11-22", "2026-12-21"]
    y-axis "stars" 23 --> 25
    line [24, 24]
```

2026-11-22 24 → 2026-12-21 24（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-20 · 置信度 mid · 依据 README sha `5a81ff70c71b` · [字段定义](../../DATASET.md)*
