# tanaikech/gemini-decisions-api-python

⭐ 3 · Python · MIT · 推送 2026-11-29 · [GitHub](https://github.com/tanaikech/gemini-decisions-api-python) · [官网](https://medium.com/google-cloud/auditing-documents-images-with-gemini-decisions-api-bbe3b8befeef) · 个人维护

**基于 Gemini Decisions API 的多模态文档审计 Python CLI**

围绕 Google 的 gemini-decision-1 模型构建的 Python CLI 与库，提供 ZOMA（零输出多模态审计）模式：将一份 Markdown/文本/PDF/图片作为共享输入，在单次请求中对最多 1,000 条结构化准则求值，输出 token 为 0。评分逻辑（置信门槛、风险反转、硬性淘汰、加权线性评分、人工复审升级）由离线确定性 Python 评估器执行；每份报告附带 RFC 8785 风格的 SHA-256 溯源摘要与 prompt/policy 契约。支持 --dry-run 离线校验、离线校准套件、表格/Markdown/JSON 输出，也可作为库导入。需 Python 3.9+ 与 Gemini API key。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 1 输入 × 最多 1,000 准则单次前向审计，0 输出 token
- OCR 免除外置：直接摄取 .md/.txt/.pdf/.png/.jpg/.jpeg/.webp
- 推理、确定性评分、加密溯源三层分离，评分部分纯离线运行
- 报告含 SHA-256 溯源摘要与 prompt/policy 契约，支持 --dry-run 离线校验

## 适用场景

- 对论文草稿按发布前清单做语义审计
- 扫描合同/RFP PDF 的风险条款并给出 PASS/FAIL 判定
- 按加权评分量表批改作文或对提案/资助申请做初筛
- 对广告创意图片做无 OCR 的合规质检

## 场景标签

`多模态` · 领域:感知与多模态

## 证据(README 行号)

> L5: A reusable, dependency-light **Python 3 CLI and library** for **Zero-Output Multimodal Auditing (ZOMA)** powered by 
> L17:  - `cli/evaluator.py` runs completely offline in pure Python to enforce confidence gates (`0.85` default), risk-fla
> L20:  - **Mode A (`audit`)**: Per-criterion `PASS` / `FAIL` / `NEEDS_REVIEW` auditing (manuscript semantic linting, cont

## 星数曲线

```mermaid
xychart-beta
    title "tanaikech/gemini-decisions-api-python 星数(近 2 点)"
    x-axis ["2026-12-02", "2026-12-06"]
    y-axis "stars" 2 --> 4
    line [3, 3]
```

2026-12-02 3 → 2026-12-06 3（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-03 · 置信度 mid · 依据 README sha `6ac547a2ec90` · [字段定义](../../DATASET.md)*
