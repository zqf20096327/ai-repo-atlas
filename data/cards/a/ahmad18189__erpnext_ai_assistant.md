# ahmad18189/erpnext_ai_assistant

⭐ 8 · Python · NOASSERTION · 推送 2026-12-08 · [GitHub](https://github.com/ahmad18189/erpnext_ai_assistant) · [官网](https://ahmad18189.github.io/) · 个人维护

**面向 Frappe/ERPNext 用户的阿拉伯语/英语 AI 助手面板**

嵌入 Desk 的对话面板：以登录用户身份和权限查询站点数据，回答计数、列表、图表与报表，并按 Approve-before-write 机制在用户确认后才写入/导入记录。支持阿拉伯语方言翻译流水线、Excel 导出、MCP 接入与 HTTP API。需用户提供 OpenAI 兼容 key；无 key 时仍保留部分固定规则理解。MIT 许可。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | NOASSERTION |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 权限感知：回答与操作仅覆盖当前登录角色可访问的记录
- Approve 机制：写入/变更/导入须用户确认后执行
- 阿拉伯语方言翻译与术语映射流水线，可关闭
- 三种接入方式：Desk 面板、MCP 客户端、HTTP API

## 适用场景

- 在 Desk 中用阿拉伯语查询欠款发票并导出 Excel
- 用一句话生成报价单草稿，确认后保存
- 通过 MCP 在 Claude/ChatGPT/Cursor 中以本人身份操作站点数据
- 上传表格核对列后经审批导入客户数据

## 场景标签

`AI 助手` `聊天机器人` `数据分析` · 领域:效率与自动化

## 证据(README 行号)

> L9: **Ask your Frappe site in Arabic or English, from the Desk you already use.**
> L75: You bring an OpenAI-compatible key and keep it in ERP AI Settings. The panel runs on your site.
> L85: All three run as the signed-in user, with that user's roles. None of them can save a record without the person pres

## 星数曲线

```mermaid
xychart-beta
    title "ahmad18189/erpnext_ai_assistant 星数(近 4 点)"
    x-axis ["2026-12-07", "2026-12-09", "2026-12-10", "2026-12-11"]
    y-axis "stars" 3 --> 9
    line [4, 7, 8, 8]
```

2026-12-07 4 → 2026-12-11 8（+4）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-07 · 置信度 high · 依据 README sha `20b0af397fd8` · [字段定义](../../DATASET.md)*
