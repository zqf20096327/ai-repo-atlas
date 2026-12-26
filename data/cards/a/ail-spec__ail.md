# ail-spec/ail

⭐ 3 · TypeScript · Apache-2.0 · 推送 2026-12-23 · [GitHub](https://github.com/ail-spec/ail) · [官网](https://ail-spec.github.io/ail/) · 组织维护

**定义 AIL 开放链接格式：让二维码/链接唤起用户自己的 AI 助手并预填提示词**

AIL 是一个开放格式规范（实验性 v0.1）：用小型 JSON manifest 描述「用预定义提示词打开用户自己的 AI 助手」的体验，含 manifest 结构、JSON Schema 校验、TypeScript 参考库（校验、隐藏字符剥离、provider 适配器）与设备兼容性测试记录。面向品牌方（博物馆、餐厅、厂商）与工具开发者，目标是让各助手与操作系统原生支持该格式。当前依赖未文档化的助手行为，规范声明 1.0 前可能有破坏性变更。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- provider-neutral manifest：JSON 描述体验，永不指定具体助手
- TypeScript 参考库提供校验、隐藏字符剥离与 provider 适配器
- compatibility/ 目录记录各助手各平台的实测兼容状态
- 安全规则：消息先展示、视为用户原话、未经确认不发送

## 适用场景

- 博物馆/展会二维码让访客用自己的助手获取讲解
- 品牌在印刷品上放一个不锁定单一助手的 AI 链接
- 开发者实现 manifest 校验或为某助手添加适配器

## 场景标签

 · 领域:AI 生态/开放格式规范

## 证据(README 行号)

> L3: **An open, provider-neutral format for links that open a person's own AI assistant with a predefined prompt.**
> L70: |`lib/`|Reference library (TypeScript): validation, hidden-character stripping, provider adapters|

## 星数曲线

```mermaid
xychart-beta
    title "ail-spec/ail 星数(近 2 点)"
    x-axis ["2026-12-21", "2026-12-26"]
    y-axis "stars" 2 --> 4
    line [3, 3]
```

2026-12-21 3 → 2026-12-26 3（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-22 · 置信度 high · 依据 README sha `e7473ee2bb0a` · [字段定义](../../DATASET.md)*
