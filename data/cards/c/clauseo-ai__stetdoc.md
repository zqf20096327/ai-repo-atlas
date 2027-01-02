# clauseo-ai/stetdoc

⭐ 17 · Rust · Apache-2.0 · 推送 2026-12-28 · [GitHub](https://github.com/clauseo-ai/stetdoc) · [官网](https://stetdoc.clauseo.chat) · 组织维护

**让 AI agent 以 Word 修订模式编辑 .docx 的 CLI/MCP 工具**

面向法律文书场景的工具：AI agent 通过其 CLI、MCP 服务器或库接口编辑 Word .docx，所有修改以真实修订记录写入并标注 agent 名称，未触及内容保持逐字节不变。机制包括：写盘前按 schema 与 Word 规则校验、条款编号计算与检索、多命中时拒绝执行并全部列出、工作副本以带引用的可读文本形式呈现。提供 Rust 库 stetdoc-core 与 npm 包 @clauseo/stetdoc 供二次开发。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 编辑以真实 Word 修订落盘，未改动内容逐字节保留
- 写盘前 schema 校验，批次编辑全成功或全不生效
- 条款编号（如 11.1）计算、检索与真实交叉引用写入
- 支持 CLI、MCP 服务器、Rust 库与 npm 包四种形态

## 适用场景

- 让 Claude Code 等 agent 直接编辑合同 .docx 并保留修订痕迹
- 批量替换合同条款且拒绝歧义匹配
- 法律团队需要 Word 文件可被他人正常打开审阅的 agent 工作流

## 场景标签

 · 领域:办公文档工具/法律科技

## 证据(README 行号)

> L3: stetdoc is how AI agents work in Word. Every change your agent makes lands in Word as a tracked change with its name
> L133: Agents that take tools instead of a shell get the same commands over the Model Context Protocol from `stetdoc mcp`
> L189: The engine is a Rust library, `stetdoc-core`, built around one handle:

## 星数曲线

```mermaid
xychart-beta
    title "clauseo-ai/stetdoc 星数(近 4 点)"
    x-axis ["2026-12-04", "2026-12-10", "2026-12-23", "2027-01-02"]
    y-axis "stars" 14 --> 18
    line [15, 16, 17, 17]
```

2026-12-04 15 → 2027-01-02 17（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 high · 依据 README sha `91bb8b3963ff` · [字段定义](../../DATASET.md)*
