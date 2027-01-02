# BigCactusLabs/dead-letter

⭐ 11 · Python · Apache-2.0 · 推送 2026-12-31 · [GitHub](https://github.com/BigCactusLabs/dead-letter) · [官网](https://pypi.org/project/dead-letter/) · 组织维护

**将 .eml/.mbox 邮件（含 Gmail Takeout）转为 LLM 就绪 Markdown 的转换器**

本地运行的 CLI/Python 库，把 .eml 文件、.mbox 归档与 Gmail Takeout ZIP 转换为带 YAML front matter 的 Markdown：拆分线程、去除签名与隐藏文本、抽取附件、解析日历事件。提供本地 Web UI、MCP server、Claude 插件与可移植 Agent Skill 五种分发形态，输出供 RAG/LLM 管道做分块索引前的文本规范化。全程本地转换，无需账号、上传或 API key；Web UI 单文件导入上限 100 MB。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 支持 .eml、.mbox 与 Gmail Takeout ZIP/TGZ 输入，转换为带 YAML front matter 的 Markdown
- 默认剥离隐藏文本（内联 CSS/HTML 属性/Unicode tag 字符），防止不可见指令进入模型
- 提供 MCP server、Claude 插件（5 个斜杠命令）与可移植 Agent Skill 三种 agent 接入方式
- 附 token 成本与保真度基准，含与 Docling、MarkItDown 等的对比基准套件

## 适用场景

- 把 Gmail Takeout 导出导入 Obsidian 等 Markdown 知识库
- RAG 索引前对邮件做规范化预处理，避免 MIME/base64 进入上下文
- 数字保存：生成不依赖单一邮件客户端的可读归档
- 通过 MCP 让 Claude/Codex 等 agent 直接调用邮件转换工具

## 场景标签

`文档解析` `知识库管理` · 领域:知识与检索

## 证据(README 行号)

> L9: **Turn `.eml` and `.mbox` email exports into clean, local, LLM-ready Markdown.**
> L38: - **RAG and LLM ingestion** — normalize message text, thread structure, links, and attachment metadata before chunk
> L53: - **MCP server** — integrate with Claude Desktop, Claude Code, Codex, and other MCP clients; converts `.eml` files 

## 星数曲线

```mermaid
xychart-beta
    title "BigCactusLabs/dead-letter 星数(近 3 点)"
    x-axis ["2026-12-16", "2026-12-30", "2027-01-02"]
    y-axis "stars" 9 --> 12
    line [10, 11, 11]
```

2026-12-16 10 → 2027-01-02 11（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-16 · 置信度 high · 依据 README sha `54222265ea7d` · [字段定义](../../DATASET.md)*
