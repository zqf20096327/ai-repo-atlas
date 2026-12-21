# HKUDS/TokenWise

⭐ 2,308 · TypeScript · MIT · 推送 2026-12-19 · [GitHub](https://github.com/HKUDS/TokenWise) · 组织维护 · 中文 README

**为 AI 编程代理压缩工具输出的 token 节省插件**

面向命令行编程代理的上下文优化插件：在工具输出进入模型前裁剪噪声内容，保留任务关键信息，支持被裁剪内容的回读（recall），并从用户实际工作流中学习新的裁剪规则。每个回答末尾展示本次节省的 token 数量。通过 hooks 或进程内集成方式接入九种代理（Claude Code、Codex、pi、DeepSeek Harness 等），也可经 MCP 供任意代理或 shell 使用。要求 Node.js 22 与 pnpm，支持 macOS 与 Linux，MIT 许可。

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

- 接入 9 个代理及任意 shell，按代理提供 hooks/进程内/MCP 等集成方式
- 被裁剪的原始输出可在 14 天内回读，数据保留在本机
- 支持从用户工作流学习裁剪规则（tokenwise learn/teach），可回滚
- 提供 saved/dashboard/report/checkup/doctor 等命令查看节省与诊断集成

## 适用场景

- 降低编程代理在多模块代码库长任务中的 token 开销
- 长文档问答场景下压缩上下文历史
- 查看代理会话逐条与累计的 token 节省明细

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L58: ## 🤖 Drop-In Plugin for the Agents You Already Use
> L156: |Any agent or shell|`tokenwise run`, recall over MCP|`tokenwise learn`|
> L118: Available on **macOS and Linux**. Integration depth varies by agent; see connection details.

## 星数曲线

```mermaid
xychart-beta
    title "HKUDS/TokenWise 星数(近 18 点)"
    x-axis ["2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-12-03", "2026-12-04", "2026-12-06", "2026-12-09", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21"]
    y-axis "stars" 2289 --> 2309
    line [2290, 2292, 2293, 2295, 2296, 2295, 2294, 2295, 2296, 2295, 2296, 2297, 2299, 2303, 2304, 2306, 2307, 2308]
```

2026-11-25 2,290 → 2026-12-21 2,308（+18）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `317f89fa81e2` · [字段定义](../../DATASET.md)*
