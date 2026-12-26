# Sereneoned/omni-im-readonly-mcp

⭐ 5 · Python · MIT · 推送 2026-12-05 · [GitHub](https://github.com/Sereneoned/omni-im-readonly-mcp) · [官网](https://sereneoned.github.io/Serene/posts/omni-im-readonly-mcp/) · 个人维护 · 中文 README

**个人 MCP 服务器：统一只读检索微信/QQ/飞书/企业微信消息与文档**

以 MCP 服务器形式运行，将微信 4.x、QQ（NTQQ）、飞书、企业微信四个平台的只读读取能力封装为 14 个统一工具，覆盖消息检索、会话上下文、群成员、文件与图片读取。共享一条多模态解析管线：解析 PDF/DOCX/XLSX/PPTX/ZIP/代码，用 SenseVoiceSmall 离线转写语音，读取飞书云文档与 WeDoc/WeDrive。所有后端采用硬编码只读白名单，无发送/删除类工具。个人平台无需企业管理员审批。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 14 个 MCP 工具统一四平台跨平台消息与文件检索
- PDF/DOCX/XLSX/PPTX/ZIP 共享解析与离线 SenseVoiceSmall 语音转写
- 构造层面严格只读：零发送/删除工具，硬编码只读白名单
- 微信 V2/WXGF 图片解码与全分辨率原图读取

## 适用场景

- 让 AI 客户端跨微信/QQ/飞书/企业微信搜索历史消息与文件
- 离线转写各平台收到的语音消息
- 让 agent 读取飞书云文档与 WeDoc/WeDrive 内容
- 个人使用，无需公司管理员审批接入

## 场景标签

`语音识别` `文档解析` · 领域:知识与检索

## 证据(README 行号)

> L7: A **strictly read-only 4-in-1 MCP Server & Antigravity Plugin** unifying **WeChat 4.x + QQ (NTQQ) + Feishu (飞书) + We
> L18: - **Strictly Read-Only by Construction**: Zero `send` / `reply` / `delete` / `create` tools; hardcoded read-only al

## 星数曲线

```mermaid
xychart-beta
    title "Sereneoned/omni-im-readonly-mcp 星数(近 2 点)"
    x-axis ["2026-12-21", "2026-12-26"]
    y-axis "stars" 4 --> 6
    line [5, 5]
```

2026-12-21 5 → 2026-12-26 5（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-22 · 置信度 mid · 依据 README sha `1a654eb9adfa` · [字段定义](../../DATASET.md)*
