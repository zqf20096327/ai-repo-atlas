# nicolasramos/odooclaw

⭐ 82 · Go · NOASSERTION · 推送 2026-12-15 · [GitHub](https://github.com/nicolasramos/odooclaw) · [官网](https://odooclaw.dev) · 个人维护

**本地运行的 Odoo ERP AI 代理：在 Discuss 内对话操作业务**

以 Go 编写、部署在用户自有硬件上的 Odoo AI 代理：驻留在 Odoo Discuss 中接收消息，通过 odoo-mcp 桥接工具执行 Odoo ORM 操作，并动态继承 Odoo 用户权限以遵循 Record Rules。功能覆盖发票 OCR 入账、销售单创建、记账与人事操作工具、双层会话记忆、SQLite 知识库检索、自我改进技能存储与确定性开发工具。网关为 OpenAI 兼容接口，模型不可知；推荐 LFM3 家族或自带微调模型（HuggingFace 开放权重），也可指向任意 OpenAI 兼容端点。MIT 许可。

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

- 驻留 Odoo Discuss，动态继承 Odoo 用户权限，防止绕过原生安全规则
- odoo-mcp 桥提供带校验、黑白名单的业务工具与 CRUD 动词
- 4 层模型无关 OCR 流水线与附件转账单/费用流程
- 自带微调模型（Light 1.2B / Medium 2.6B / Vision）以 GGUF/MLX 格式发布在 HuggingFace

## 适用场景

- 在 Odoo 聊天中让 AI 代理代为创建销售订单、查询记录
- 扫描 PDF 供应商发票自动生成账单或采购单
- 员工通过语音消息与代理交互（STT/TTS）
- 全本地部署、数据不出自有服务器的 ERP 场景

## 场景标签

`OCR` `语音合成` `聊天机器人` · 领域:对话与助手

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
*卡片 v1 · prompt 1.4 · 生成 2026-12-13 · 置信度 mid · 依据 README sha `44a6468968a7` · [字段定义](../../DATASET.md)*
