# ArthurJZL/canpii

⭐ 3 · Python · Apache-2.0 · 推送 2026-11-28 · [GitHub](https://github.com/ArthurJZL/canpii) · [官网](https://pypi.org/project/canpii/) · 个人维护

**为 Presidio 补充加拿大 PII 识别器的 Python 库**

基于 Presidio PatternRecognizer API 构建的独立社区包，提供安大略/魁北克/BC 等省健康卡号、护照、CRA 商业编号、银行账户与驾照识别器，支持英文与法文上下文词匹配，附 PIPEDA/PHIPA/魁北克 Law 25 预设。可通过 pip 安装并以一行 register_all() 接入现有 AnalyzerEngine；识别器可导出为 LiteLLM、IBM ContextForge 及通用 MCP/API 网关用的正则配置，但导出会丢失校验逻辑。基准为自建合成语料，作者声明非真实世界准确率估计。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 覆盖 5 类加拿大标识符：健康卡、护照、BN、银行账户、驾照（EN/FR）
- PIPEDA / PHIPA / Québec Law 25 实体预设
- 导出 LiteLLM / ContextForge / 通用 MCP 网关正则格式
- 内置双语合成基准（1,750 句）与回归测试方法

## 适用场景

- 在处理加拿大医疗、银行、政府数据的 LLM 网关前做 PII 脱敏
- 给现有 Presidio 分析管线补充加拿大实体识别
- 日志/分析入库前对加拿大标识符做匿名化或可逆假名化

## 场景标签

 · 领域:数据隐私/NLP 工具

## 证据(README 行号)

> L1: canpii: detect the Canadian PII that Presidio misses
> L45: Presidio is the most widely used open-source PII detector, but for Canada it ships only `CA_SIN` and `CA_POSTAL_COD
> L52: pip install canpii

## 星数曲线

```mermaid
xychart-beta
    title "ArthurJZL/canpii 星数(近 2 点)"
    x-axis ["2026-12-10", "2026-12-11"]
    y-axis "stars" 2 --> 4
    line [3, 3]
```

2026-12-10 3 → 2026-12-11 3（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-11 · 置信度 high · 依据 README sha `620cd2fdd630` · [字段定义](../../DATASET.md)*
