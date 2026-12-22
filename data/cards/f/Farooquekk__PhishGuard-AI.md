# Farooquekk/PhishGuard-AI

⭐ 3 · Python · 推送 2026-12-13 · [GitHub](https://github.com/Farooquekk/PhishGuard-AI) · [官网](https://phishguardai.tech) · 组织维护

**面向企业的多渠道社工钓鱼模拟培训平台**

基于 Django 与 Google Gemini 构建的网络安全培训应用：在邮件、语音电话、深度伪造视频、二维码扫码与社交私信五个模拟渠道中，由 AI 生成钓鱼/合法混合场景，用户判断真伪、标注红旗信号并写理由。评分采用 80% Python 代码判定 + LLM 评阅解释的混合机制；场景生成用纯 Python BM25 检索 59 张威胁卡片做 RAG 锚定，并带三级降级管线——无 API key 时回落到内置离线题库仍可运行。提供前后测配对统计（配对 t 检验、Cohen's d）、讲师控制台、游戏化进度与可 QR 验证的结业证书，已部署于 AWS EC2 + RDS。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `none` | — |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 五类攻击渠道模拟：邮件（含 SPF/DKIM/DMARC 头）、语音、深度伪造视频、QR、私信
- 80% 代码评分 + Gemini 仅评阅文字解释，误报合法消息记 0 分
- 纯 Python BM25 检索 59 张威胁卡片，无需付费向量数据库
- 三级降级管线：无 API key 时使用内置离线场景库

## 适用场景

- 对企业员工开展多渠道钓鱼防范演练与培训
- 讲师通过班级前后测数据量化培训效果并导出 CSV
- 在预算受限环境用离线题库运行安全意识训练
- 发放带 QR 验证的安全培训结业证书

## 场景标签

`RAG` `网络安全` · 领域:知识与检索

## 证据(README 行号)

> L7: PhishGuard AI is a cybersecurity training and behavioral measurement app built with Django and Google Gemini. Instea
> L33:  **80% of each score is calculated in Python** (verdict accuracy, red-flag picks with penalties for false alarms, a
> L37:  Generated scenarios must pass JSON schema and safety checks with one retry. If the primary Gemini model hits rate 

## 星数曲线

```mermaid
xychart-beta
    title "Farooquekk/PhishGuard-AI 星数(近 2 点)"
    x-axis ["2026-12-19", "2026-12-22"]
    y-axis "stars" 2 --> 4
    line [3, 3]
```

2026-12-19 3 → 2026-12-22 3（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 high · 依据 README sha `af4bb7331a27` · [字段定义](../../DATASET.md)*
