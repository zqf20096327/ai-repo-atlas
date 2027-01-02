# ryanduguid/DrDebits

⭐ 14 · Rust · Apache-2.0 · 推送 2027-01-01 · [GitHub](https://github.com/ryanduguid/DrDebits) · [官网](https://duguid.com.au/tools/refusals/#drdebits) · 个人维护

**面向澳洲税务从业者的 LLM 护栏与合规检查工具**

DrDebits 将 TPB 框架、APES 110、APES 220 及 AML/CTF 义务转化为可用于起草、研究、计算与复核环节的实操控制规则，以 drdebits.md 提示文件形式加载到宿主（如 Claude Code）的项目上下文中，并附带 153 条行为测试用例。核心机制包括 HARD_STOP 拒答规则、drdebits_build gate 可执行文件对草稿的结构检查与十进制精确重算（拦截 ARITHMETIC_ERROR 等错误类）、引文与事实的封闭清单复核。README 明确声明不认证合规、不替代注册从业者的判断，且当前版本无经人工确认的模型运行记录。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 将 APES 110、TPB Code、AML/CTF 转为可操作的提示层护栏与拒答规则（HARD_STOP）
- drdebits_build gate 离线检查草稿结构并精确重算所有 written 计算
- --facts/--authorities/--source 提供事实溯源、引文封闭清单与逐字引用复核
- 153 条行为测试用例，预编译二进制经 Sigstore 签名验证

## 适用场景

- 为税务/BAS 代理的 LLM 辅助起草设置职业伦理与合规护栏
- 在依靠 AI 草稿前用 gate 命令拦截计算错误与违规结论
- 对草稿中引用的法条与裁定做封闭清单复核

## 场景标签

`模型评测` · 领域:评测与运维

## 证据(README 行号)

> L31: DrDebits converts the Tax Practitioners Board framework, APES 110, APES 220 and the sector's AML/CTF obligations in
> L37: Supply `drdebits.md` as persistent project context at the highest configurable instruction tier beneath immutable p
> L56: host run the `drdebits_build` executable's `gate` command on each high-impact

## 星数曲线

```mermaid
xychart-beta
    title "ryanduguid/DrDebits 星数(近 2 点)"
    x-axis ["2026-12-27", "2027-01-02"]
    y-axis "stars" 13 --> 15
    line [14, 14]
```

2026-12-27 14 → 2027-01-02 14（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 high · 依据 README sha `8d6602d835af` · [字段定义](../../DATASET.md)*
