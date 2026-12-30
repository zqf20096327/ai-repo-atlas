# nicolasramos/odooclaw

⭐ 82 · Go · NOASSERTION · 推送 2026-12-29 · [GitHub](https://github.com/nicolasramos/odooclaw) · [官网](https://odooclaw.dev) · 个人维护

**给 Odoo 用户在站内运行本地 AI 助手的 Agent**

以 Go 编写的 Odoo 本地 AI Agent，嵌入 Odoo Discuss 对话中执行业务操作，继承 Odoo 用户权限与记录规则以防越权。通过 odoo-mcp 桥提供 ORM 工具、OCR 发票处理、语音转录/合成、定时任务与会话产物记录。自带 HuggingFace 发布的微调模型（Light 1.2B / Medium 2.6B / Vision），网关为 OpenAI 兼容、模型无关，亦接受任意本地或云端端点。一键安装脚本在 Linux 构建 llama.cpp、在 Apple Silicon 使用 oMLX/MLX。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 驻留 Odoo Discuss，动态继承 Odoo 用户权限与 Record Rules
- 自带三个开源权重微调模型（Apache-2.0/MIT），一键安装脚本按 OS 选择 llama.cpp 或 oMLX/MLX 运行时
- OpenAI 兼容网关，支持任意本地（llama.cpp/oMLX/Ollama/vLLM）或云端提供商端点
- odoo-mcp MCP 服务器提供发票 OCR、银行对账、工时、费用等业务工具

## 适用场景

- 在 Odoo 聊天中让 AI 助手创建销售单、供应商账单等业务记录
- 扫描 PDF 发票自动提取字段并生成凭证，无需云端服务
- 给员工安排定时例程任务并留存可审查的会话产物

## 场景标签

`AI 助手` `OCR` · 领域:对话与助手

## 证据(README 行号)

> L103: - 🤝 **Odoo Discuss Integration**: Talk to the AI directly from your Odoo chat.
> L108: - 🔐 **Native Permission Inheritance**: Secure by default. The AI dynamically assumes Odoo user permissions, preven

## 星数曲线

```mermaid
xychart-beta
    title "nicolasramos/odooclaw 星数(近 3 点)"
    x-axis ["2026-12-14", "2026-12-15", "2026-12-30"]
    y-axis "stars" 79 --> 83
    line [80, 82, 82]
```

2026-12-14 80 → 2026-12-30 82（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-30 · 置信度 mid · 依据 README sha `94c06b6f074a` · [字段定义](../../DATASET.md)*
