# devaineias/firefly-financial-ai

⭐ 3 · Python · AGPL-3.0 · 推送 2026-12-20 · [GitHub](https://github.com/devaineias/firefly-financial-ai) · 个人维护

**为 Firefly III 提供本地 AI 财务分析与收据处理的 Docker 套件**

围绕 Firefly III 记账系统的本地化组件集合：只读财务分析服务（20 个 MCP 工具，现金流/预算/分类分析、HTML 报告）、收据导入器（Tesseract OCR 与本地视觉模型、数量/折扣/价格核对、写入前人工审批）及可选 Android 扫描器。通过 Open WebUI 与本地 Ollama 模型对话查询财务；无云模型依赖。beta 阶段收据导入仅限 EUR，需要既有 Firefly III 安装、两个个人访问令牌与足够内存/存储。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `viral` | AGPL-3.0 |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 20 个只读 MCP 工具的财务分析服务，确定性计算加 HTML 报告
- 希腊语/英语 Tesseract OCR 与本地视觉模型处理收据，写入前人工审批
- 本地 Ollama 推理，日常使用无需远程 AI 服务
- 容器间权限隔离：分析服务不挂载收据、网关不持有 Firefly 令牌

## 适用场景

- 用自然语言查询自己的现金流、预算与分类支出
- 拍照扫描超市收据并核对后导入 Firefly III
- 在不使用云端模型的前提下保持个人财务数据本地化

## 场景标签

`OCR` `数据分析` · 领域:效率与自动化

## 证据(README 行号)

> L3: **Local AI-assisted financial analysis and receipt processing for Firefly III.**
> L9: Use a local language model to ask questions about your finances, but leave accounting calculations, receipt reconcil
> L86: Open <http://localhost:3000>. Create the first local administrator account and restrict signup. In Open WebUI's adm

## 星数曲线

```mermaid
xychart-beta
    title "devaineias/firefly-financial-ai 星数(近 2 点)"
    x-axis ["2026-12-17", "2026-12-23"]
    y-axis "stars" 2 --> 4
    line [3, 3]
```

2026-12-17 3 → 2026-12-23 3（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-16 · 置信度 high · 依据 README sha `82bceff6d09b` · [字段定义](../../DATASET.md)*
