# HKUDS/TokenWise

⭐ 2,310 · TypeScript · MIT · 推送 2026-12-21 · [GitHub](https://github.com/HKUDS/TokenWise) · 组织维护 · 中文 README

**给 AI 编码代理做上下文精简，节省 token 的插件工具**

面向已在使用编码代理的开发者的上下文优化工具：在工具输出进入模型前做裁剪过滤、去重重复读文件，并提供可回溯被裁剪内容的压缩与记忆机制；通过学习真实工作流生成自定义精简规则，并统计每次响应与累计的 token 节省量。以 drop-in 方式接入 9 个代理（Claude Code、Codex、GitHub Copilot CLI 等）及任意 shell，MIT 许可，macOS/Linux 可用，数据保存在本机。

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

- 接入 9 个代理与任意 shell，drop-in 使用无需配置
- 可回溯的压缩机制（tokenwise recall 取回原始内容）
- 从工作流学习精简规则（tokenwise teach/learn/rules）
- 实时展示每次响应的节省 token 与百分比

## 适用场景

- 为使用 Claude Code/Codex 等代理的日常编码任务降低 token 消耗
- 大型多模块代码库的长周期软件工程中控制上下文成本
- 长文档深度问答场景中精简历史上下文

## 场景标签

 · 领域:AI 代理工具链/开发效率

## 证据(README 行号)

> L61: ## 🤖 Drop-In Plugin for the Agents You Already Use
> L159: |Any agent or shell|`tokenwise run`, recall over MCP|`tokenwise learn`|

## 星数曲线

```mermaid
xychart-beta
    title "HKUDS/TokenWise 星数(近 21 点)"
    x-axis ["2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-12-03", "2026-12-04", "2026-12-06", "2026-12-09", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24"]
    y-axis "stars" 2288 --> 2312
    line [2290, 2292, 2293, 2295, 2296, 2295, 2294, 2295, 2296, 2295, 2296, 2297, 2299, 2303, 2304, 2306, 2307, 2308, 2307, 2310, 2310]
```

2026-11-25 2,290 → 2026-12-24 2,310（+20）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-22 · 置信度 high · 依据 README sha `c574f3a779eb` · [字段定义](../../DATASET.md)*
