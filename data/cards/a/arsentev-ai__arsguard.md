# arsentev-ai/arsguard

⭐ 9 · Python · MIT · 推送 2026-12-13 · [GitHub](https://github.com/arsentev-ai/arsguard) · [官网](https://arsentev.ai/research/arsguard) · 个人维护

**在 AI agent 读取前检测英/西/俄文本中提示注入的本地神经网络**

基于 mDeBERTa-v3-base 微调的约 280M 参数文本分类器，输出 SAFE/INJECTION 标签与分数，覆盖英文、西班牙文、俄文本地训练数据；长文本按 512 token 重叠窗口扫描取最高分。提供 Python 库、CLI（退出码 1 可作流水线门控）、transformers pipeline 直用与 stdio MCP server 四种使用方式，模型权重 1.1 GB 从 Hugging Face 下载，本地运行无 API 调用。MIT 许可，训练数据排除非商业来源。训练细节：24.1 万样本、38k 原生三语攻击对、四轮训练按外部测试集选轮。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | `cpu-ok` | |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- SAFE/INJECTION 二分类，512 token 重叠窗口扫描长文档
- Python 库 / CLI / transformers pipeline / MCP server 四种接入方式
- 英/西/俄三语原生攻击训练数据，训练数据排除非商业许可来源
- CPU 可运行，权重 1.1 GB，本地推理无 API 调用

## 适用场景

- 让 agent 在读取邮件、网页、简历、工具输出前先做注入检测
- CLI 退出码接入 CI 或数据流水线拦截可疑文本
- 通过 MCP server 让 Claude Desktop/Cursor 等客户端自行检查文本
- 嵌入商业产品做内容进入模型前的过滤层

## 场景标签

`网络安全` · 领域:学习与行业

## 证据(README 行号)

> L9: **ArsGuard is an open-source neural network by Evgenii Arsentev that detects prompt injections — hidden instructions
> L17: |What it is|Text classifier (`SAFE` / `INJECTION`) fine-tuned from mDeBERTa-v3-base, about 280M parameters|
> L64: Pass all outside content through ArsGuard before it reaches the model. This covers tool results, fetched web pages,

## 星数曲线

```mermaid
xychart-beta
    title "arsentev-ai/arsguard 星数(近 6 点)"
    x-axis ["2026-12-06", "2026-12-07", "2026-12-09", "2026-12-14", "2026-12-16", "2026-12-26"]
    y-axis "stars" 4 --> 10
    line [5, 6, 7, 8, 9, 9]
```

2026-12-06 5 → 2026-12-26 9（+4）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-06 · 置信度 high · 依据 README sha `0f456b392860` · [字段定义](../../DATASET.md)*
