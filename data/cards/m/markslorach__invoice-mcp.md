# markslorach/invoice-mcp

⭐ 13 · TypeScript · MIT · 推送 2026-12-10 · [GitHub](https://github.com/markslorach/invoice-mcp) · 个人维护

**MCP 服务器：在 Claude 桌面端用自然语言生成 PDF 发票**

基于 Model Context Protocol SDK 的 Node 服务器，接入 Claude Desktop 后可在对话中用自然语言指令生成 PDF 发票，支持简要或明细式提示、缺失信息补全确认，可附直链 JPG/PNG/WebP logo（不支持 SVG）。发票模板经 invoice-template.tsx 与 styles.ts 编辑，带本地预览应用（Vite，localhost:5173）。源码安装需 Node v18+。正在测试 LM Studio 本地模型兼容性，作者声明本地模型可能返回错误。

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

- 通过 MCP 协议接入 Claude Desktop，自然语言生成 PDF 发票
- 发票模板可通过 TSX/样式文件编辑并本地预览
- 提供预填业务信息的项目指令模板以保证输出一致性
- 正在测试 LM Studio 本地模型兼容性

## 适用场景

- 自由职业者在 Claude Desktop 对话中给客户开发票
- 按小时费率生成含多项服务明细的发票
- 自定义发票模板样式后本地预览效果

## 场景标签

`代码生成` · 领域:编码与开发

## 证据(README 行号)

> L5: A Model Context Protocol server for creating PDF invoices using natural language.
> L125: - Model Context Protocol SDK
> L28: Add the following json to your Claude Desktop config file -

## 星数曲线

```mermaid
xychart-beta
    title "markslorach/invoice-mcp 星数(近 2 点)"
    x-axis ["2026-12-04", "2027-01-02"]
    y-axis "stars" 12 --> 14
    line [13, 13]
```

2026-12-04 13 → 2027-01-02 13（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-29 · 置信度 high · 依据 README sha `e76295f46297` · [字段定义](../../DATASET.md)*
