# VeraTools/vera

⭐ 169 · Rust · MIT · 推送 2026-12-27 · [GitHub](https://github.com/VeraTools/vera) · 个人维护

**为编程 agent 提供本地代码搜索的工具：按行为/符号/调用方/路由定位代码**

Vera 是面向编程 agent 的本地代码搜索引擎：对仓库建索引后，按自然语言、符号、函数调用方、HTTP 路由或环境变量读取位置返回排序结果，并附文件路径与行号。以单个二进制运行，默认在 CPU 本地运行、无需服务器与 API key；setup 下载 17 MB 嵌入模型后可离线使用。通过 `vera agent install` 安装 skill 教 agent 何时调用，也可作为 MCP server 接入 MCP 客户端。API 模式（嵌入+可选 reranker）为可选替代。README 注明 callers 按语法树名称匹配，未经类型检查器解析；自测基准为自跑，token 减少仅 API 模式具统计显著性。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 按行为、符号、调用方、HTTP 路由、环境变量读取五种方式检索，返回文件路径与行号
- 单二进制、CPU 本地运行，索引存于 .vera/ 且默认离线可用
- 提供 agent skill 安装与 MCP server 两种接入编程 agent 的方式
- vera update / vera watch 支持编辑后增量与持续重建索引

## 适用场景

- 让 Claude Code/Codex/Cursor 等 agent 用自然语言检索代码库
- 在陌生仓库中快速概览结构（vera overview）与接口实现
- 离线环境下查找函数调用方与 HTTP 路由

## 场景标签

`语义搜索` · 领域:知识与检索

## 证据(README 行号)

> L12: **Local code search for coding agents. Ask in plain words, get the functions that answer.**
> L108: The skill tells the agent when to search with Vera and when `rg` or reading a file is the better choice. For clien

## 星数曲线

```mermaid
xychart-beta
    title "VeraTools/vera 星数(近 12 点)"
    x-axis ["2026-11-25", "2026-11-27", "2026-11-28", "2026-12-02", "2026-12-04", "2026-12-13", "2026-12-16", "2026-12-23", "2026-12-24", "2026-12-27", "2027-01-01", "2027-01-02"]
    y-axis "stars" 152 --> 170
    line [153, 154, 155, 156, 158, 163, 165, 166, 167, 168, 169, 169]
```

2026-11-25 153 → 2027-01-02 169（+16）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-28 · 置信度 high · 依据 README sha `3eac7ee442d9` · [字段定义](../../DATASET.md)*
