# nicolasramos/odooclaw

⭐ 82 · Go · NOASSERTION · 推送 2026-12-17 · [GitHub](https://github.com/nicolasramos/odooclaw) · [官网](https://odooclaw.dev) · 个人维护

**在 Odoo Discuss 内对话的本地运行 AI ERP 智能体**

面向 Odoo ERP 用户的本地 AI 智能体：驻留在 Odoo Discuss 中，继承 Odoo 用户权限并按记录规则执行 ORM 操作，覆盖发票 OCR 入账、销售订单创建、考勤工时、银行对账等业务工具，以及语音转写/合成、知识库检索、会话记忆与自我改进技能存储。模型可本地运行（llama.cpp/oMLX）或指向任意 OpenAI 兼容端点；安装采用一键脚本，Mac 上使用 MLX，Linux 使用 llama.cpp。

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

- 通过 odoo-mcp 桥提供权限继承的 Odoo ORM 工具（含 denylist/allowlist 控制）
- 自训练开源权重模型（Light 1.2B / Medium 2.6B / Vision）发布在 HuggingFace
- 4 层模型无关 OCR 管线处理 PDF 发票并生成供应商账单
- 自我改进技能机制：skill_write/patch/rollback 存于版本化 SQLite

## 适用场景

- 在 Odoo 聊天里直接让 AI 建销售单、录账单
- 本地扫描 PDF 发票自动生成供应商账单
- 员工发送语音便签并自动转写为业务记录

## 场景标签

`语音识别` `OCR` `文档解析` · 领域:知识与检索

## 证据(README 行号)

> L103: - 🤝 **Odoo Discuss Integration**: Talk to the AI directly from your Odoo chat.
> L104: - 🔐 **Native Permission Inheritance**: Secure by default. The AI dynamically assumes Odoo user permissions, preven
> L105: - 🧠 **Intelligent ORM Bridge**: High-precision tool execution. The `odoo-mcp` bridge provides modular tools with s

## 星数曲线

```mermaid
xychart-beta
    title "nicolasramos/odooclaw 星数(近 3 点)"
    x-axis ["2026-12-14", "2026-12-15", "2026-12-17"]
    y-axis "stars" 79 --> 83
    line [80, 82, 82]
```

2026-12-14 80 → 2026-12-17 82（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 mid · 依据 README sha `00308877551c` · [字段定义](../../DATASET.md)*
