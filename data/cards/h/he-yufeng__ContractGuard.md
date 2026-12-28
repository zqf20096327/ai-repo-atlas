# he-yufeng/ContractGuard

⭐ 156 · Python · MIT · 推送 2026-12-27 · [GitHub](https://github.com/he-yufeng/ContractGuard) · 个人维护 · 中文 README

**面向普通人的合同风险扫描 CLI：上传合同输出红旗条款**

命令行形式的合同分析 agent：读取 PDF/DOCX/RTF/TXT/MD 文档，自动检测合同类型（租约、NDA、雇佣、SaaS 条款等 7 类），调用 LLM 逐条审查并将发现归类为红旗、警告、已有保护与缺失保护，生成 A+ 到 F 的公平性评分。另设确定性法条清单与 LLM 并行运行，支持 cn 与 us-ca 两个法域，逐项返回 violation/ok/unknown。输出为终端 Rich 报告，可导出 Markdown/JSON/HTML；--json 适配 CI/CD。README 声明这是教育工具而非法律建议。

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

- LLM 分析结果按 Pydantic 结构化输出，含公平性评分（A+ 至 F）
- 确定性法条清单与 LLM 并行校验，支持 cn 与 us-ca 法域，缺失或无法判定时如实返回 unknown
- 支持任意 OpenAI 兼容 API，含 Ollama 本地模型路径
- DOCX 解析保留修订痕迹为 [deleted:]/[inserted:] 标记

## 适用场景

- 签约前扫描租房合同、NDA、雇佣协议中的风险条款
- 在 CI/CD 中用 --json 对合同做批量结构化分析
- 用本地 Ollama 模型分析涉隐私的合同文件

## 场景标签

`文档解析` · 领域:知识与检索

## 证据(README 行号)

> L3: Upload any contract → get red flags, unfair terms, and plain-English explanations in seconds.
> L16: **ContractGuard** changes that. It's an open-source AI agent that reads every clause of your contract, flags proble
> L130: 3. **Analyze** — The AI agent reviews every clause and categorizes findings into four groups:

## 星数曲线

```mermaid
xychart-beta
    title "he-yufeng/ContractGuard 星数(近 5 点)"
    x-axis ["2026-11-29", "2026-12-02", "2026-12-13", "2026-12-19", "2026-12-28"]
    y-axis "stars" 152 --> 157
    line [153, 154, 155, 156, 156]
```

2026-11-29 153 → 2026-12-28 156（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-28 · 置信度 high · 依据 README sha `f5a3b45ab853` · [字段定义](../../DATASET.md)*
