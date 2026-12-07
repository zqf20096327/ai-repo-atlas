# khanhtq29vn/contextcraft

⭐ 66 · Zig · MIT · 推送 2026-12-03 · [GitHub](https://github.com/khanhtq29vn/contextcraft) · [官网](https://khanhtq29vn.github.io/contextcraft/) · 个人维护

**为 LLM 生成预算内代码库上下文的压缩工具**

ContextCraft 按任务相关性与依赖关系对仓库文件排序，在给定 token 预算内选择完整源码、大纲或文件路径，生成代码库上下文。引擎以 Zig 实现，提供原生 CLI（Linux/macOS/Windows 二进制）与类型化 Python SDK，输出支持 Markdown、JSON、XML 三种格式。面向需要将代码库内容交给 LLM 的开发者。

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

- 按任务相关性与依赖关系（PageRank）排序文件
- token 预算内选择 full source/outlines/paths 三级粒度
- Zig 引擎提供原生 CLI 与类型化 Python SDK
- 输出 Markdown、JSON、XML 格式

## 适用场景

- 把仓库代码打包成符合 token 上限的提示上下文
- 为编码 agent 提供任务相关的代码片段选集

## 场景标签

`RAG` · 领域:知识与检索

## 证据(README 行号)

> L16: ContextCraft ranks repository files by task relevance and dependencies, then
> L17: selects full source, outlines, or paths to fit a token budget. The Zig engine
> L25: |contextcraft-ai|PyPI|Typed Python SDK with an optional Click CLI|

## 星数曲线

```mermaid
xychart-beta
    title "khanhtq29vn/contextcraft 星数(近 4 点)"
    x-axis ["2026-11-07", "2026-11-08", "2026-11-27", "2026-12-07"]
    y-axis "stars" 37 --> 68
    line [39, 65, 66, 66]
```

2026-11-07 39 → 2026-12-07 66（+27）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-06 · 置信度 high · 依据 README sha `72d515218785` · [字段定义](../../DATASET.md)*
