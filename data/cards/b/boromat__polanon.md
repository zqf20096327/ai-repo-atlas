# boromat/polanon

⭐ 46 · Python · MIT · 推送 2026-12-31 · [GitHub](https://github.com/boromat/polanon) · [官网](https://boromat.pl/polanon/) · 个人维护

**波兰语优先的可逆 PII 脱敏库：让 LLM 调用只见到令牌**

在提示词离开本机前对波兰语个人数据做可逆掩码（伪匿名化），模型只接收 `<OSOBA_1>` 类稳定令牌，回答在本地恢复原文，支持流式恢复。核心仅用 Python 标准库；规则模式覆盖带校验和的 PESEL/NIP/REGON/IBAN/银行卡、JWT、密钥、邮箱、电话，及七种语法格变位的波兰人名；可选 spaCy pl_core_news_md 模型增强 NER。提供三种使用方式：pip 库、面向 OpenAI/Anthropic 兼容 API 的 Docker 网关、以及浏览器版免安装页面。MIT 许可，附基准与标注数据。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 校验和验证的 PESEL/NIP/REGON/IBAN/银行卡检测与七格变位人名识别
- 掩码映射留在本进程，模型只见稳定令牌，回答支持流式恢复
- Docker 网关以 OpenAI/Anthropic 兼容端点接入既有工具
- 附 5,255 值公开数据基准、68 条标注文本与 MIT 许可

## 适用场景

- 让内部工具调用 OpenAI/Anthropic 时不外泄客户个人数据
- 对 Word/Excel/PDF/CSV 文档先脱敏再交给 AI 处理
- 为波兰语数据构建合规的 RAG 流程
- 在浏览器里手动脱敏一段文本后粘贴回 AI 回答还原

## 场景标签

`RAG` · 领域:知识与检索

## 证据(README 行号)

> L9: **Reversible PII masking for LLM calls, Polish-first.** Mask personal data before a prompt leaves
> L24: **Without writing code**, with the gateway in Docker. Claude Code, n8n, Open WebUI, LibreChat,
> L31: docker run --rm -p 127.0.0.1:8787:8787 -e POLANON_UPSTREAM_KEY -e POLANON_GATEWAY_KEY \

## 星数曲线

```mermaid
xychart-beta
    title "boromat/polanon 星数(近 7 点)"
    x-axis ["2026-12-04", "2026-12-06", "2026-12-09", "2026-12-17", "2026-12-25", "2026-12-31", "2027-01-02"]
    y-axis "stars" 42 --> 47
    line [43, 44, 43, 44, 45, 46, 46]
```

2026-12-04 43 → 2027-01-02 46（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-01 · 置信度 high · 依据 README sha `404c7eef501e` · [字段定义](../../DATASET.md)*
