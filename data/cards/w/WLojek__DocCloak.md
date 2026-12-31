# WLojek/DocCloak

⭐ 37 · TypeScript · AGPL-3.0 · 推送 2026-12-21 · [GitHub](https://github.com/WLojek/DocCloak) · [官网](https://doccloak.com) · 个人维护

**浏览器本地运行的文档脱敏工具：分享给 AI 前替换 PII，回复后还原**

在浏览器内运行的文档匿名化工具：对文本、DOCX、PDF、XLSX 和图片先做 PII 检测与替换（本地 ML 模型经 ONNX Runtime WebAssembly + 178 条正则，14 种实体类型），把脱敏后的内容交给 ChatGPT、Claude、Gemini 等 AI 服务，再把 AI 回复粘贴回来还原原始名称。全程无服务器、无上传、首次加载后可离线使用；支持类型化占位符、实体传播、Word/PDF 原格式导出与还原报告。许可为 AGPL-3.0。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `viral` | AGPL-3.0 |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 本地 ML 模型 + 178 条正则的混合检测，覆盖 14 种实体类型与 19 个地区的规则
- 9 个可切换检测模型，含 GLiNER/BardS.ai 等，带大小与精度描述，下载经 SHA-256 校验
- 类型化占位符与实体传播，AI 回复粘贴回来即可还原原名（含 Word 文档内还原）
- 无服务器无上传，Service Worker 支持首次加载后离线使用

## 适用场景

- 律师在让 AI 审阅合同条款前隐去客户姓名
- 医院在用 AI 做研究前去除病历中的患者标识
- 在报告中匿名化公司数据后再生成 AI 摘要
- 处理敏感数据时防止 API 密钥等凭据发给 AI

## 场景标签

`文档解析` · 领域:知识与检索

## 证据(README 行号)

> L9: DocCloak is an open-source document anonymizer that strips personally identifiable information (PII) before you shar
> L11: Everything runs in your browser. No server, no API calls, no data leaves your machine.
> L26: 2. **Redact** - DocCloak detects names, emails, phone numbers, addresses, and other PII using a local ML model + re

## 星数曲线

```mermaid
xychart-beta
    title "WLojek/DocCloak 星数(近 4 点)"
    x-axis ["2026-12-23", "2026-12-27", "2026-12-28", "2026-12-31"]
    y-axis "stars" 34 --> 38
    line [35, 36, 37, 37]
```

2026-12-23 35 → 2026-12-31 37（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-23 · 置信度 high · 依据 README sha `c11554ff99e5` · [字段定义](../../DATASET.md)*
