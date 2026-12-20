# he-yufeng/ContractGuard

⭐ 156 · Python · MIT · 推送 2026-12-17 · [GitHub](https://github.com/he-yufeng/ContractGuard) · 个人维护 · 中文 README

**面向个人用户的合同 AI 审查 CLI：标出风险条款并解释**

CLI 与 Python 库形式的合同分析 agent：解析 PDF/DOCX/TXT 等文档，用 LLM 检测合同类型，将条款分为红旗/警告/保护/缺失保护四类，并给出公平性评分与修改建议。内置按司法辖区（中国/加州）运行的确定性法规清单校验，输出终端报告或导出 Markdown/JSON/HTML。通过 OpenAI 兼容 API 接入任意 LLM，支持本地 Ollama 保证数据不出本机；上限约 3 万 token，文档过长会被截断；明确声明非法律建议。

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

- 四类条款分类（红旗/警告/保护/缺失保护）与 A+~F 公平性评分
- 司法辖区感知的确定性法规清单校验（PRC 劳动法/民法典、加州民法典）
- 支持 PDF/DOCX/TXT/MD/RTF，扫描版 PDF 走 OCR
- --json 输出 Pydantic 结构化结果，可嵌入 CI/CD

## 适用场景

- 签约前检查租房合同里的隐形罚则
- 审查雇佣合同中的竞业限制与知识产权归属条款
- 本地模型模式下私密分析合同不上传云端

## 场景标签

`文档解析` · 领域:知识与检索

## 证据(README 行号)

> L16: **ContractGuard** changes that. It's an open-source AI agent that reads every clause of your contract, flags proble
> L130: 3. **Analyze** — The AI agent reviews every clause and categorizes findings into four groups:
> L138: 5. **Verify** — A deterministic statute checklist runs alongside the LLM, checking the rules where a wrong answer 

## 星数曲线

```mermaid
xychart-beta
    title "he-yufeng/ContractGuard 星数(近 6 点)"
    x-axis ["2026-11-21", "2026-11-23", "2026-12-02", "2026-12-13", "2026-12-19", "2026-12-20"]
    y-axis "stars" 151 --> 157
    line [152, 153, 154, 155, 156, 156]
```

2026-11-21 152 → 2026-12-20 156（+4）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 high · 依据 README sha `47b47e5b755e` · [字段定义](../../DATASET.md)*
