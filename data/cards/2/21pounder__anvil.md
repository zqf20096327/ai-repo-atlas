# 21pounder/anvil

⭐ 121 · TypeScript · Apache-2.0 · 推送 2026-12-23 · [GitHub](https://github.com/21pounder/anvil) · 个人维护 · 中文 README

**终端编码 agent：自然语言描述目标直达可运行代码**

开源终端编码 agent，与 Codex、Claude Code 同类：用自然语言描述目标后，可探索代码库、规划变更、跨文件编辑并用测试验证；复杂任务可委托并行子代理处理探索、实现与验证。支持会话保存与恢复（anvil -c）、上下文压缩、项目记忆与任务列表。通过 npm 安装，需 Node.js 22+ 与所选提供商的 API key；支持内置提供商及 OpenAI 兼容网关，凭据优先存入系统 keychain。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 并行子代理委托探索、实现与验证任务
- 会话保存/恢复与上下文压缩，支持长任务跨中断续作
- 内置多提供商或 OpenAI 兼容自定义网关，终端内查看用量与成本
- 支持 MCP 服务器、skills、slash commands、hooks 与插件扩展

## 适用场景

- 在终端里用自然语言让 agent 修改代码并跑测试验证
- 长任务中断后用 anvil -c 继续之前的会话
- 接入自建 OpenAI 兼容网关或 DeepSeek/智谱/豆包等 API

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L5: Anvil is an open-source terminal coding agent in the same category as Codex and Claude Code. Many of its interaction
> L22: - **Work in your repository.** Read and search files, apply edits, run shell commands and tests, and review diffs i
> L62: Open the project directory you want Anvil to work in and run `anvil`. On first launch, choose OpenAI, Anthropic, Cu

## 星数曲线

```mermaid
xychart-beta
    title "21pounder/anvil 星数(近 5 点)"
    x-axis ["2026-12-12", "2026-12-16", "2026-12-27", "2026-12-31", "2027-01-02"]
    y-axis "stars" 120 --> 124
    line [121, 123, 122, 121, 121]
```

2026-12-12 121 → 2027-01-02 121（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 high · 依据 README sha `72c8f15673ac` · [字段定义](../../DATASET.md)*
