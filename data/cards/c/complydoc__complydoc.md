# complydoc/complydoc

⭐ 73 · Python · MIT · 推送 2026-12-31 · [GitHub](https://github.com/complydoc/complydoc) · [官网](complydoc.io) · 组织维护

**Python 安全文档加载器：LLM/RAG 读取前脱敏 PII 并清除隐藏注入文本**

complydoc 为 LLM 或 RAG 索引加载 PDF、Word、Excel、PowerPoint、HTML、Markdown 与邮件文件，内置安全步骤：按成本路由选择每页读取器、脱敏个人与金融标识符、移除肉眼不可见但模型可读的隐藏文本与 prompt injection，并给出是否可安全使用的判定（verdict）。输出可对接 LangChain、LlamaIndex 文档格式，也可清洗已有加载器的结果。默认在本地运行且阻断出站连接，名称级脱敏需安装可选模型。另提供查看器 UI、MCP 服务与 CI 检查的 GitHub Action。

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

- 加载文档时移除隐藏白字文本与 prompt injection，输出 verdict 判定
- 脱敏个人与金融标识符（姓名/公司需安装可选名称模型）
- 页面路由器按成本选择文本层或视觉模型读取（基准中 25% 页面送视觉模型）
- 提供 LangChain/LlamaIndex 格式输出、MCP 服务器与 CI GitHub Action

## 适用场景

- 给 RAG 索引提供文档前防止数据泄露和隐藏指令进入模型
- 把含 PII 的 PDF 送 ChatGPT 或 Claude 前先脱敏
- 在简历/CV 等文档中检查白字与 prompt injection
- 在 CI 中按 policy.yaml 批量检查文档目录

## 场景标签

`网络安全` `文档解析` · 领域:知识与检索

## 证据(README 行号)

> L17: complydoc loads PDF, Word, Excel, PowerPoint, HTML, Markdown and email files for an LLM or a RAG
> L18: index, with the security steps built in. It masks personal data (PII) and removes hidden white
> L19: text and prompt injection before a model reads the file. It is MIT licensed and runs on your
> L163: complydoc runs on your machine and every run blocks outbound connections. `complydoc mcp` reads

## 星数曲线

```mermaid
xychart-beta
    title "complydoc/complydoc 星数(近 17 点)"
    x-axis ["2026-12-04", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-26", "2026-12-28", "2026-12-30", "2026-12-31", "2027-01-01", "2027-01-02"]
    y-axis "stars" 4 --> 79
    line [10, 11, 12, 14, 23, 28, 34, 40, 47, 49, 51, 52, 56, 58, 64, 73, 73]
```

2026-12-04 10 → 2027-01-02 73（+63）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-01 · 置信度 high · 依据 README sha `cfe6cd22a474` · [字段定义](../../DATASET.md)*
