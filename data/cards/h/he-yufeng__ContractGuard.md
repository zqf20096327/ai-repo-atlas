# he-yufeng/ContractGuard

⭐ 156 · Python · MIT · 推送 2026-12-30 · [GitHub](https://github.com/he-yufeng/ContractGuard) · 个人维护

**上传合同即输出红旗条款与解释的 CLI AI agent**

命令行工具：读取 PDF/DOCX/RTF/TXT/MD 合同文本，用 LLM 自动识别合同类型并逐条审查，将结果分为红旗、警告、保护条款、缺失保护四类，并生成 A+ 到 F 的公平性评分。同时运行确定性的法条核对清单，支持中国与美国加州两类辖区。默认走 OpenAI 兼容 API，可配置 OpenRouter、OpenAI、Ollama 本地模型等。MIT 许可，Python 3.10+，README 明确声明不构成法律意见。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 四类分级（红旗/警告/保护/缺失保护）加公平性评分输出
- 确定性法条核对清单与 LLM 并行，--jurisdiction 支持 cn/us-ca
- PDF/DOCX/RTF/TXT/MD 多格式解析，DOCX 保留修订痕迹
- --json 输出 Pydantic 结构化结果，退出码可用于 CI/CD

## 适用场景

- 签租约或劳动合同前快速查看红旗条款
- 用本地 Ollama 模型审查涉隐私合同
- CI/CD 中对合同做结构化批量扫描

## 场景标签

`文档解析` · 领域:知识与检索

## 证据(README 行号)

> L3: Upload any contract → get red flags, unfair terms, and plain-English explanations in seconds.
> L16: **ContractGuard** changes that. It's an open-source AI agent that reads every clause of your contract, flags proble
> L130: 3. **Analyze** — The AI agent reviews every clause and categorizes findings into four groups:

## 星数曲线

```mermaid
xychart-beta
    title "he-yufeng/ContractGuard 星数(近 4 点)"
    x-axis ["2026-12-02", "2026-12-13", "2026-12-19", "2026-12-31"]
    y-axis "stars" 153 --> 157
    line [154, 155, 156, 156]
```

2026-12-02 154 → 2026-12-31 156（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-31 · 置信度 high · 依据 README sha `976d5539b6cf` · [字段定义](../../DATASET.md)*
