# solo812/Contexture

⭐ 10 · HTML · AGPL-3.0 · 推送 2026-12-31 · [GitHub](https://github.com/solo812/Contexture) · [官网](https://github.com/solo812/Contexture#readme) · 个人维护

**为团队与 AI 编码代理共享单一产品知识库的开发工具**

在应用仓库中生成并维护一份以结构化记录组成的 Git 版本产品指南，覆盖业务规则、功能、界面、代码路径与测试的关联。同一记录通过三种渠道读取：应用内的上下文提示、面向产品/QA/干系人的门户，以及面向 Codex、Claude Code、Gemini CLI 的内置只读 MCP 服务器。记录为 contexture/ 目录下的 JSON，随代码提交评审；本地以 Docker 运行门户与 API，Agent tasks 需配置 provider。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `viral` | AGPL-3.0 |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 内置只读 MCP 服务器，按问题、规则 ID、页面地址或文件路径检索记录
- 记录为 Git 中的 JSON 文件，规则变更需人工评审，代理不能批准业务规则
- 应用内开发检查器仅在开发构建加载，追踪页面/组件到规则与测试
- 支持 post-commit 钩子自动刷新引用文档与生成架构/时序图

## 适用场景

- 让每个编码代理会话自动获取相关业务规则与测试证据
- 产品负责人用自然语言维护规则并关联功能与界面
- 在应用内发现文档与实际行为不一致并提交评审
- 新人通过版本化的产品指南了解系统决策

## 场景标签

`编码 Agent` `知识库管理` · 领域:编码与开发

## 证据(README 行号)

> L4:  One living product guide, versioned in Git, that your team reads in the app and your coding agents read over MCP.
> L34: |🤖 **In your coding agent**|Codex, Claude Code, Gemini CLI|A built-in read-only MCP server returns a short brief: t

## 星数曲线

```mermaid
xychart-beta
    title "solo812/Contexture 星数(近 6 点)"
    x-axis ["2026-12-18", "2026-12-19", "2026-12-20", "2026-12-24", "2026-12-30", "2027-01-02"]
    y-axis "stars" 5 --> 11
    line [6, 7, 8, 9, 10, 10]
```

2026-12-18 6 → 2027-01-02 10（+4）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 high · 依据 README sha `ae9ac6fbd17b` · [字段定义](../../DATASET.md)*
