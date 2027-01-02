# he-yufeng/ContractGuard

⭐ 156 · Python · MIT · 推送 2027-01-01 · [GitHub](https://github.com/he-yufeng/ContractGuard) · 个人维护 · 中文 README

**上传合同，AI 秒级输出红旗条款与通俗解释**

CLI 优先的合同审阅工具：解析 PDF/DOCX/RTF/TXT/MD 文档后，调用任意 OpenAI 兼容 API 的 LLM 自动识别合同类型（租约、NDA、雇佣、SaaS 等），将条款归类为红旗、警告、保护、缺失保护四类并给出 A+~F 公平性评分。LLM 之外并行运行确定性的法条核对清单，支持按司法辖区（中国劳动法/加州民法典）校验试用期、押金上限、利率上限等。MIT 许可，Python 3.10+，支持 --json 供 CI 集成。FAQ 明确声明非法律意见。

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

- 四类结构化条款分析（红旗/警告/保护/缺失保护）加公平性评分
- 确定性法条核对清单，支持 cn / us-ca 司法辖区自动识别
- 支持任意 OpenAI 兼容 API，含 Ollama 本地模式（数据不出本机）
- --json 输出可解析，退出码规范，可用于 CI/CD

## 适用场景

- 签约前扫描租房合同，查看隐藏罚则与押金条款
- 审查 offer 的竞业限制与知识产权归属条款
- 本地模型模式下分析涉密合同，数据不上传云端
- 批处理合同文件并解析 JSON 结果做进一步分析

## 场景标签

`文档解析` `文档问答` · 领域:知识与检索

## 证据(README 行号)

> L3: Upload any contract → get red flags, unfair terms, and plain-English explanations in seconds.
> L130: 3. **Analyze** — The AI agent reviews every clause and categorizes findings into four groups:
> L146: ContractGuard uses the OpenAI-compatible API format, so it works with virtually any LLM provider:

## 星数曲线

```mermaid
xychart-beta
    title "he-yufeng/ContractGuard 星数(近 4 点)"
    x-axis ["2026-12-04", "2026-12-13", "2026-12-19", "2027-01-02"]
    y-axis "stars" 153 --> 157
    line [154, 155, 156, 156]
```

2026-12-04 154 → 2027-01-02 156（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-02 · 置信度 high · 依据 README sha `2b290da80c1d` · [字段定义](../../DATASET.md)*
