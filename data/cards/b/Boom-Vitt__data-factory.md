# Boom-Vitt/data-factory

⭐ 18 · Python · MIT · 推送 2026-12-25 · [GitHub](https://github.com/Boom-Vitt/data-factory) · 个人维护

**给多 AI agent 提供本机共享记忆与对话收集的 MCP 服务器**

以 MCP 服务器形式提供：AI agent（Claude Code、Codex、Gemini CLI、Claude desktop 等）通过它读取同一份本机 Markdown 笔记库，实现一次告知、各端共享规则与事实；按客户/目录隔离可见范围，新数据可覆盖旧数据在回答中的出现。附「工厂」模块扫描 agent 已写入的 transcript，汇总为 JSONL 并可导出用于 fine-tune；笔记可作 Obsidian vault 打开；存储时替换常见格式密钥；支持部署到 VPS 按 token 分组访问。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- MCP 服务器形式，多 agent 共享同一份 .md 笔记库
- GraphRAG 检索：关键词、语义（需自建 embedding server）与链接跳转，结果定位到文件与行
- 收集各 agent transcript 为 JSONL，支持导出 fine-tune，无 hook 注入 agent
- 存储时对常见密钥格式做 [REDACTED] 替换，数据目录不进仓库

## 适用场景

- 让 Claude Code 与 Codex 等多个 agent 共享项目规则，不必逐个重复告知
- 汇总各 AI 工具的历史对话并统一搜索
- 把积累的对话导出为微调数据集
- 在 VPS 上部署后多台机器按任务 token 访问同一记忆库

## 场景标签

`知识库管理` `Agent 记忆` · 领域:Agent 开发

## 证据(README 行号)

> L12: ### ความจำชุดเดียวที่ AI ทุกตัวของคุณใช้ร่วมกัน เก็บบนเครื่องคุณเอง
> L14: บอก AI ตัวหนึ่งครั้งเดียว ตัวอื่นก็รู้ด้วย ลูกค้าแต่ละรายแยกกัน และข้อมูลเก่าที่ถูกแทนแล้วจะไม่กลับมาอยู่ในคำตอบ ทั
> L61: |**ทุกบทสนทนาอยู่ที่เดียว**|อ่าน transcript ที่ agent เขียนไว้อยู่แล้ว ไม่ต้องมี hook ค้นได้ และส่งออกไป fine-tune 

## 星数曲线

```mermaid
xychart-beta
    title "Boom-Vitt/data-factory 星数(近 7 点)"
    x-axis ["2026-11-28", "2026-12-02", "2026-12-16", "2026-12-18", "2026-12-25", "2026-12-26", "2026-12-27"]
    y-axis "stars" 6 --> 19
    line [7, 8, 9, 10, 14, 16, 18]
```

2026-11-28 7 → 2026-12-27 18（+11）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 mid · 依据 README sha `056dc7da99e7` · [字段定义](../../DATASET.md)*
