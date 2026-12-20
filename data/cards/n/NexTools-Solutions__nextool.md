# NexTools-Solutions/nextool

⭐ 26 · PHP · NOASSERTION · 推送 2026-12-19 · [GitHub](https://github.com/NexTools-Solutions/nextool) · [官网](https://linkedin.com/in/richard-ti/) · 组织维护

**GLPI 帮助台的多模块功能中心插件**

面向 GLPI 10/11/12 的模块化插件：在 GLPI 单一界面内提供模块目录，按需启用，覆盖工单、通知、安全、资产与流程等场景。免费模块包括 AI Assist（工单摘要、回复建议、情感分析与自动分类）、Barcode、CVE Scan、Telegram/WhatsApp Bot、Zabbix 集成等；另有需许可的模块（电子签名、多级审批、库存管理等）。提供 Linux 自动安装脚本与手动安装两种途径，要求 PHP 扩展与 cron 定时任务。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- AI Assist 模块：工单摘要、回复建议、情感分析、自动分诊，支持自带 API key 或托管模式
- 兼容 GLPI 10/11/12，同一安装包覆盖三个版本
- 20 余个免费模块与多个许可模块，统一目录与安装引导
- 安装脚本带 SHA256 校验与包签名验证（sodium/openssl）

## 适用场景

- 为 GLPI 工单系统加装 AI 摘要与自动分诊
- 通过 Telegram/WhatsApp 接收和交互工单通知
- 检查 GLPI 服务器安全配置并扫描已知漏洞
- 将 Zabbix 监控告警与 GLPI 资产和工单打通

## 场景标签

`AI 助手` `聊天机器人` · 领域:对话与助手

## 证据(README 行号)

> L3: O **NexTool Solutions** é um hub de soluções dentro do GLPI: você habilita apenas o que precisa e mantém tudo centra
> L37:  Descrição: IA no chamado e na base de conhecimento – resumo, sugestão de resposta, análise de sentimento, triagem 

## 星数曲线

```mermaid
xychart-beta
    title "NexTools-Solutions/nextool 星数(近 2 点)"
    x-axis ["2026-11-21", "2026-12-20"]
    y-axis "stars" 25 --> 27
    line [26, 26]
```

2026-11-21 26 → 2026-12-20 26（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `7e158dd4411c` · [字段定义](../../DATASET.md)*
