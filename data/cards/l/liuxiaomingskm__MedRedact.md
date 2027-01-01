# liuxiaomingskm/MedRedact

⭐ 241 · JavaScript · MIT · 推送 2026-11-22 · [GitHub](https://github.com/liuxiaomingskm/MedRedact) · 个人维护

**给临床笔记在浏览器内做 HIPAA Safe Harbor 脱敏再一键还原**

纯浏览器端运行的去标识化工具：按 HIPAA Safe Harbor 的 18 类标识符处理临床文本，生成 [NAME_1] 等一致占位符，支持占位符/仅年份/随机偏移三种日期策略，AI 回复后可一键还原（re-identify）。核心引擎为无依赖纯函数 JS，可在浏览器或 Node 调用，附带 Web 界面与 14 个引擎测试。README 明确声明不构成合规认证，输出需人工复核，当前仅支持英文与美国格式。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 覆盖 HIPAA Safe Harbor 18 类标识符，15 类自动检测
- 三种日期策略（占位符/仅年份/随机±365天偏移），保留时间间隔的临床含义
- 一键还原 AI 回复，映射关系本地保存
- 零依赖 JS 引擎，可在浏览器或 Node 调用

## 适用场景

- 医生想把出院小结粘贴给 LLM 做总结前先脱敏
- 健康科技团队给 LLM 流水线加一层 PHI 防护
- 研究者结构化病历数据时隐藏患者身份信息

## 场景标签

 · 领域:医疗/隐私与合规工具

## 证据(README 行号)

> L29: **MedRedact** de-identifies the note *in your browser*, against the 18 identifiers of the **HIPAA Safe Harbor** met
> L148:  MIT © 2026 liuxiaomingskm · No server · No analytics · No PHI leaves your device

## 星数曲线

```mermaid
xychart-beta
    title "liuxiaomingskm/MedRedact 星数(近 7 点)"
    x-axis ["2026-12-21", "2026-12-22", "2026-12-24", "2026-12-26", "2026-12-28", "2026-12-30", "2027-01-01"]
    y-axis "stars" 240 --> 246
    line [245, 243, 242, 243, 242, 241, 241]
```

2026-12-21 245 → 2027-01-01 241（-4）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-20 · 置信度 mid · 依据 README sha `a41a74a236ec` · [字段定义](../../DATASET.md)*
