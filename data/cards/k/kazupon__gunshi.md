# kazupon/gunshi

⭐ 483 · TypeScript · MIT · 推送 2026-12-24 · [GitHub](https://github.com/kazupon/gunshi) · [官网](https://gunshi.dev) · 个人维护

**供人类与 AI agent 使用的 JavaScript 命令行库**

Gunshi 是一个用于构建命令行界面的 JavaScript 库。它提供声明式命令配置、基于 args-tokens 的类型安全参数解析、可组合的子命令与懒加载、可插拔的渲染器（用法生成、校验错误、帮助信息）、内置国际化（locale 感知与多语言资源管理），以及带依赖管理和生命周期钩子的插件系统。面向需要构建 CLI 的开发者，其命令 API 设计考虑了 AI agent 调用场景：支持 JSON 输出并检测 AI agent。通过 npm 安装，MIT 许可，示例和部分文档由 cline 与 claude 3.7 sonnet 生成。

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

- 声明式命令配置与 args-tokens 类型安全参数解析
- 子命令模块化组合、上下文共享与懒加载
- 可插拔渲染器与插件系统（依赖管理、生命周期钩子）
- JSON 输出与 AI agent 检测，内置国际化

## 适用场景

- 用 TypeScript 构建带子命令的现代 CLI 工具
- 构建供编码 agent 调用的命令行工具
- 需要多语言帮助输出的 CLI 项目

## 场景标签

 · 领域:开发工具/命令行库

## 证据(README 行号)

> L9: Gunshi is a JavaScript command-line library, your strategist for CLIs that humans and AI agents use.
> L18: - 📏 **Simple & AI agent friendly**: Commands with simple APIs, output as JSON, and detects AI agents.

## 星数曲线

```mermaid
xychart-beta
    title "kazupon/gunshi 星数(近 10 点)"
    x-axis ["2026-11-25", "2026-11-30", "2026-12-03", "2026-12-04", "2026-12-10", "2026-12-17", "2026-12-19", "2026-12-20", "2026-12-23", "2026-12-24"]
    y-axis "stars" 478 --> 484
    line [479, 480, 479, 481, 479, 480, 481, 482, 483, 483]
```

2026-11-25 479 → 2026-12-24 483（+4）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `099909106b3c` · [字段定义](../../DATASET.md)*
