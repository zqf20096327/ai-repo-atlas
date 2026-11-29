# lightsifter/sift-light

⭐ 104 · JavaScript · AGPL-3.0 · 推送 2026-11-02 · [GitHub](https://github.com/lightsifter/sift-light) · 个人维护 · 中文 README

**面向 AI agent 的本地证据优先搜索插件**

本地通用搜索插件，帮助 agent 定位文件、文档、笔记与日志等文本材料：少量命中直接返回文本与位置，大量命中先返回文件与片段地图，支持书签式续读、多条件组合、按文件夹收窄范围。默认走精确匹配路径不加载嵌入模型；可选启用本地 Concept 模型提供语义/hybrid 搜索，带分批处理、缓存、长任务 operationId 续跑与来源验证机制。不提供语言服务级导航（定义/引用等），明确拒绝此类请求。通过 npm 安装，面向 Pi、OMP、MCP 客户端等宿主。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `viral` | AGPL-3.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 精确/概念/hybrid 三种搜索模式，语义候选显式标注且不取代字面证据
- 长任务返回 operationId 与 nextRequest 续跑，不重启查询
- 嵌入缓存（512 MiB）、分批 200 文件处理与全局合并排序
- mode: audit 输出覆盖回执，validate 校验已存证据是否过期

## 适用场景

- 让 agent 在本地仓库中查找错误信息、句子或符号
- 大范围搜索时先看文件地图再决定读什么
- 记住的措辞不准时用自然语言混合检索
- 校验此前的搜索证据在源文件变更后是否仍有效

## 场景标签

`语义搜索` · 领域:知识与检索

## 证据(README 行号)

> L5: **sift-light — Evidence-first search for AI agents.**
> L7: **A general-purpose local search plugin that helps agents find files, documents, notes, logs and other text material
> L27: For routine development work, searches with a known name, symbol, filename or error text use the fast exact path by
> L62: Use `mode: "capabilities"` with the project root for a compact, names-only inventory. JavaScript, TypeScript and TS

## 星数曲线

```mermaid
xychart-beta
    title "lightsifter/sift-light 星数(近 7 点)"
    x-axis ["2026-10-27", "2026-10-28", "2026-11-06", "2026-11-08", "2026-11-11", "2026-11-14", "2026-11-29"]
    y-axis "stars" 98 --> 105
    line [99, 102, 99, 102, 103, 104, 104]
```

2026-10-27 99 → 2026-11-29 104（+5）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-29 · 置信度 high · 依据 README sha `3f24290dbfa7` · [字段定义](../../DATASET.md)*
