# vinaykolupula/ContxtAI

⭐ 39 · TypeScript · Apache-2.0 · 推送 2026-11-10 · [GitHub](https://github.com/vinaykolupula/ContxtAI) · [官网](https://contxtai.vinaykolupula.com) · 个人维护

**隐私优先浏览器扩展：一次构建 AI 上下文，注入多个平台**

以浏览器扩展形式提供的可移植上下文管理工具：用户创建含项目、偏好、写作风格等字段的可复用上下文档案，一键注入到支持的 AI 平台聊天框；支持从既有对话中提取信息蒸馏为档案、划词保存片段、上下文长度预警（ thermometer 与 fade warning），并在注入前本地扫描掩蔽敏感数据。上下文全部本地存储于浏览器 IndexedDB，无账号、无遥测。pnpm monorepo 结构，含 core 引擎与 Plasmo 扩展两个包，也可从 Chrome 商店安装。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 一键上下文注入，适配 5 个平台的富文本编辑器桥接
- 从 AI 对话中自动提取并蒸馏为可复用上下文档案
- 本地敏感信息扫描与掩蔽（如密码、AWS key）
- 上下文长度预算提示与超长对话遗忘重注入

## 适用场景

- 在 ChatGPT/Claude/Gemini 等平台间切换时不再重复介绍项目背景
- 把品牌语气、编码规范沉淀为可切换的上下文档案
- 避免把含密码的代码粘贴给 AI 时泄露敏感信息

## 场景标签

`提示工程` · 领域:Agent 开发

## 证据(README 行号)

> L17:  Your Privacy-First Browser Extension for AI Context Management.
> L78: Inject your selected context directly into supported AI platforms with a single click. No more copy-pasting project
> L145: ## Supported Platforms

## 星数曲线

```mermaid
xychart-beta
    title "vinaykolupula/ContxtAI 星数(近 9 点)"
    x-axis ["2026-11-26", "2026-11-28", "2026-11-30", "2026-12-07", "2026-12-13", "2026-12-14", "2026-12-18", "2026-12-21", "2026-12-25"]
    y-axis "stars" 30 --> 40
    line [31, 32, 33, 34, 35, 36, 37, 39, 39]
```

2026-11-26 31 → 2026-12-25 39（+8）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-08 · 置信度 mid · 依据 README sha `505502c75557` · [字段定义](../../DATASET.md)*
