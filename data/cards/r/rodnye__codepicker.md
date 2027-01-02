# rodnye/codepicker

⭐ 17 · TypeScript · MIT · 推送 2026-12-31 · [GitHub](https://github.com/rodnye/codepicker) · [官网](http://rodny.is-a.dev/codepicker/es) · 个人维护

**命令行工具：把代码与 LLM 往返于 Markdown**

双向 CLI：`pick` 按 glob 模式把代码库切片转为结构化 Markdown（可复制到剪贴板），`apply` 把 LLM 回复的 Markdown 中的代码块写回文件，使用 codepick 格式打包整文件内容而非 diff。面向在既有代码库中与 LLM 聊天协作的开发者。关键机制：噪声容忍解析（忽略解释文本只取代码）、`-D` 附加格式说明引导模型、`.gitignore` 感知、二进制文件以元数据替代、支持从远程仓库读取代码、`@codepicker-shell` 块可在确认后执行删除/移动等命令。通过 npm 全局安装。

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

- 双向工作流：pick 提取上下文、apply 把 Markdown 写回文件
- codepick 格式打包整文件内容，apply 忽略代码块外的解释文本
- 支持远程仓库读取（指定 commit/branch/tag）与 Markdown 备份/恢复
- -D 标志附加完整格式规范，引导模型按格式回复

## 适用场景

- 把项目上下文一次性粘贴给 LLM 修改代码，再应用其回复
- 用 Markdown 文件做代码快照备份与恢复
- 从远程仓库提取代码片段供 LLM 分析

## 场景标签

`提示工程` · 领域:Agent 开发

## 证据(README 行号)

> L19: `codepicker` is a **bidirectional CLI** that turns your codebase into structured Markdown—and back again!
> L21: It’s designed to make working with LLMs on real projects **fast and predictable**. Instead of juggling files manual
> L40: To apply the copied LLM response, a format called codepick is used. This is perfectly parsed, and —unlike diffs or 

## 星数曲线

```mermaid
xychart-beta
    title "rodnye/codepicker 星数(近 4 点)"
    x-axis ["2026-12-04", "2026-12-09", "2026-12-23", "2027-01-02"]
    y-axis "stars" 14 --> 18
    line [15, 16, 17, 17]
```

2026-12-04 15 → 2027-01-02 17（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 high · 依据 README sha `ad6d2662f0df` · [字段定义](../../DATASET.md)*
