# dboudreau00/Countersign

⭐ 58 · JavaScript · AGPL-3.0 · 推送 2026-12-23 · [GitHub](https://github.com/dboudreau00/Countersign) · 个人维护

**从自有文档起草带引用的 RFP/RFI 回答的自托管工具**

自托管的问卷回答工作台：导入政策、产品文档与历史回答构建知识库，读取 RFP/RFI/RFQ 问卷（表格按列导入、PDF/Word/粘贴文本由 AI 提取），为每个问题起草答案并列出引用段落与文档不支持的表述。覆盖检查与表格导入不调用 AI。支持多人共享知识库的团队模式、token 访问控制与速率限制，回答可回填到发行方原表格并保留格式。整个应用为一个 HTML 文件，可本地打开、Node 服务、Windows/Linux 服务、Docker 或 Claude artifact 运行。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `viral` | AGPL-3.0 |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 每个答案附引用段落，标注文档不支持的表述与无法回答的问题
- 覆盖检查无需 AI 调用，指出缺失主题
- 回答回填发行方原表格，保留字体、公式、下拉与条件格式
- 单 HTML 文件，支持本地打开、Node 服务、Docker 与 Claude artifact 运行

## 适用场景

- 安全问卷与 RFP 的批量起草与人工审批
- 团队共享知识库多人协作回答投标问卷
- 从旧问卷积累 approved 答案供下次复用

## 场景标签

`RAG` `文档问答` · 领域:知识与检索

## 证据(README 行号)

> L12: Add your policies, product documents and past answers. Load the questionnaire. Countersign
> L19: Claude, Gemini or any OpenAI-compatible model. There is no account to make.

## 星数曲线

```mermaid
xychart-beta
    title "dboudreau00/Countersign 星数(近 4 点)"
    x-axis ["2026-11-25", "2026-12-05", "2026-12-12", "2026-12-24"]
    y-axis "stars" 57 --> 60
    line [58, 59, 58, 58]
```

2026-11-25 58 → 2026-12-24 58（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-24 · 置信度 high · 依据 README sha `b72bf0a51197` · [字段定义](../../DATASET.md)*
