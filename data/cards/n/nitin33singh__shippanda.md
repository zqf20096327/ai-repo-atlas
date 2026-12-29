# nitin33singh/shippanda

⭐ 5 · TypeScript · MIT · 推送 2026-12-26 · [GitHub](https://github.com/nitin33singh/shippanda) · [官网](https://www.npmjs.com/package/shippanda) · 个人维护

**校验编码 agent 完成声明并节省 token 的质量检查工具**

面向使用 Claude Code 等编码 agent 的开发者：对 agent 的"测试通过"声明做证据核验（依据最后一次编辑后是否真的运行），捕获复制代码、泄露密钥与 lint/类型错误，并将长会话压缩为约 1k token 的任务胶囊以降低成本。提供 verify/check/stats/run 等子命令，可用 GitHub Action 作为合并门禁，本地运行、无需 API key。支持 JavaScript/TypeScript/Python/PHP 等技术栈。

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

- 核验"tests pass"声明：检查测试是否在最后一次编辑后真实运行
- 任务胶囊机制：约 1k token 替代 160k 上下文重发，支持崩溃/用量限制后恢复
- 捕获复制代码、泄露密钥、lint 与类型错误，并在编辑时回传 agent
- 硬预算控制（--budget 必填）与 GitHub Action 合并门禁

## 适用场景

- 核验编码 agent 声称的测试结果是否属实
- 在每次编辑时拦截复制代码与泄露的密钥
- 分析 agent 会话的 token 与费用去向
- 在 CI/PR 中设置质量门禁

## 场景标签

`代码审查` · 领域:编码与开发

## 证据(README 行号)

> L74: 2. **ShipPanda checks the result itself.** After each attempt it runs your tests, typecheck, lint and build with yo
> L139: **Set it up in Claude Code** with the plugin. It brings the hooks and a short workflow skill:

## 星数曲线

```mermaid
xychart-beta
    title "nitin33singh/shippanda 星数(近 3 点)"
    x-axis ["2026-12-16", "2026-12-28", "2026-12-29"]
    y-axis "stars" 2 --> 6
    line [3, 5, 5]
```

2026-12-16 3 → 2026-12-29 5（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-16 · 置信度 high · 依据 README sha `e4dcafa0c8d9` · [字段定义](../../DATASET.md)*
