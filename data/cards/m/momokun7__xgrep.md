# momokun7/xgrep

⭐ 25 · Rust · Apache-2.0 · 推送 2026-12-29 · [GitHub](https://github.com/momokun7/xgrep) · [官网](https://crates.io/crates/xgrep-search) · 个人维护

**给开发者的三 gram 索引代码搜索引擎，内置 MCP 服务 AI 工具**

Rust 编写的索引式代码搜索工具：首次搜索时自动构建 trigram 倒排索引，后续重复搜索以毫秒级返回；`--find` 模式定位文件，`--format llm` 输出 token 截断的 Markdown 结果。通过 `xg serve` 暴露 MCP 服务（search、find_definitions、outline、repo_map 等工具），供 Claude Code、Cursor 等 AI 编码工具调用。语法感知功能依赖 tree-sitter（Rust/Python/JS/Go/Java/C/C++/Ruby），npm 与 pip 包默认不含。宽泛分布的模式可能慢于逐行扫描工具。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- trigram 倒排索引，重复搜索毫秒级返回，索引体积约为源码 8%
- 内置 MCP 服务器，提供 10 个搜索/语法/文件读取工具，按 max_tokens 截断
- --changed/--since/--in-diff 等 git 感知搜索与 .gitignore 支持
- 支持 cargo/npm/pip 三种安装方式及 Releases 预编译二进制

## 适用场景

- 对同一大型代码库反复执行代码搜索
- 为 Claude Code/Cursor 等 AI 编码工具提供快速索引搜索
- 快速定位项目中的文件（替代 fd/find）
- 在 git diff 或提交历史中搜索变更内容

## 场景标签

 · 领域:开发者工具/代码搜索

## 证据(README 行号)

> L8: Ultra-fast indexed code search engine with MCP server for AI coding tools.
> L10: Pre-builds a trigram inverted index, then searches in milliseconds. Designed for repeated searches on large codebas
> L98: xgrep runs as an MCP server, giving AI coding tools fast indexed search.

## 星数曲线

```mermaid
xychart-beta
    title "momokun7/xgrep 星数(近 4 点)"
    x-axis ["2026-12-02", "2026-12-25", "2026-12-31", "2027-01-01"]
    y-axis "stars" 22 --> 26
    line [23, 24, 25, 25]
```

2026-12-02 23 → 2027-01-01 25（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-20 · 置信度 high · 依据 README sha `e5ebad9567f3` · [字段定义](../../DATASET.md)*
