# V-CodeSmith/nuxt-llm-context

⭐ 7 · Python · 推送 2026-11-27 · [GitHub](https://github.com/V-CodeSmith/nuxt-llm-context) · 个人维护

**为 Nuxt 项目生成压缩 llms.txt 以减少 LLM 上下文浪费的模块与 CLI**

以 Nuxt 模块和 CLI 两种形态提供：扫描项目结构，经解析导入、构建依赖图、加权 PageRank 排序，将文件分为 core/supporting/ignorable，生成含目录树、路由表与死代码报告的 llms.txt（可选 AGENTS.md），并带 maxTokens 软上限压缩。分析引擎为 Python 标准库实现，未检测到 CPython ≥3.9 时通过 uv 自动获取用户级解释器。全部本地运行，不外传源码；解析为启发式正则，变量导入与运行时注册组件不解析。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `none` | — |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 加权 PageRank 对文件依赖图排序并分类 core/supporting/ignorable
- 提供 dev 端点、composable、插件与 CLI 四种使用面
- maxTokens 软上限按序删减章节以压缩输出
- 全部本地运行，源码不离开本机

## 适用场景

- 为 Cursor/Copilot 等编码助手提供项目结构摘要而非整个仓库
- 在 CI 或 pre-commit 钩子中用 --fail-on-unused 检测未引用组件
- 通过 watch 模式在开发时保持 llms.txt 与代码同步

## 场景标签

 · 领域:开发者工具/LLM 上下文管理

## 证据(README 行号)

> L3: **Give your AI coding assistant a map of your Nuxt project instead of the whole repository.**
> L22: Everything runs locally: no source code leaves your machine.

## 星数曲线

```mermaid
xychart-beta
    title "V-CodeSmith/nuxt-llm-context 星数(近 4 点)"
    x-axis ["2026-11-29", "2026-12-03", "2026-12-14", "2026-12-22"]
    y-axis "stars" 4 --> 8
    line [5, 6, 7, 7]
```

2026-11-29 5 → 2026-12-22 7（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-29 · 置信度 mid · 依据 README sha `211a449385db` · [字段定义](../../DATASET.md)*
