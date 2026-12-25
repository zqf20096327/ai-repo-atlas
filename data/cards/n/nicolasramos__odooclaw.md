# nicolasramos/odooclaw

⭐ 82 · Go · NOASSERTION · 推送 2026-12-24 · [GitHub](https://github.com/nicolasramos/odooclaw) · [官网](https://odooclaw.dev) · 个人维护

**给 Odoo 用户的本地 AI agent：在 Discuss 内处理 ERP 操作**

以 Go 编写的本地 AI agent，嵌入 Odoo Discuss 对话中，通过 odoo-mcp 桥接执行 Odoo ORM 工具（创建销售订单、记账、银行对账等），并动态继承 Odoo 用户权限以防越权。默认使用作者自训练并发布于 HuggingFace 的微调模型（Light/Medium/Vision），也可通过 OpenAI 兼容网关接入任意本地或云端端点；带 4 层 OCR 发票管道、双层记忆、技能自我改进存储与语音转写/合成。MIT 许可，v1.2 提供一键本地安装脚本。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | `cpu-ok` | |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 在 Odoo Discuss 中对话操作 ERP，权限动态继承用户 Security Rights/Record Rules
- 自训练微调模型（Light 1.2B/Medium 2.6B/Vision）发布于 HuggingFace，开放权重
- odoo-mcp 桥提供 100+ 工具，含 OCR 发票管道、语音 STT/TTS 与 MCP 服务器
- 一键本地安装脚本自动检测 OS 并选择 llama.cpp/oMLX 运行时

## 适用场景

- 在 Odoo 聊天里用自然语言创建销售订单、记账、核对账期
- 把 PDF 发票附件自动转成 vendor bill 并做 OCR 校验
- 在本地硬件上运行 ERP AI 助手而不把数据发给云端
- 员工通过语音消息与 ERP 助手交互（转写与合成）

## 场景标签

`AI 助手` `OCR` `语音识别` `语音合成` · 领域:对话与助手

## 证据(README 行号)

> L21: - **LFM3 (recommended base family)**: LFM3-1.7B for chat and native tool calling, LFM3-Omni-2B for multimodal work 
> L103: - 🤝 **Odoo Discuss Integration**: Talk to the AI directly from your Odoo chat.
> L105: - 🧠 **Intelligent ORM Bridge**: High-precision tool execution. The `odoo-mcp` bridge provides modular tools with s

## 星数曲线

```mermaid
xychart-beta
    title "nicolasramos/odooclaw 星数(近 3 点)"
    x-axis ["2026-12-14", "2026-12-15", "2026-12-25"]
    y-axis "stars" 79 --> 83
    line [80, 82, 82]
```

2026-12-14 80 → 2026-12-25 82（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 mid · 依据 README sha `d2778c2cdd63` · [字段定义](../../DATASET.md)*
