# HikaruEgashira/parsentry

⭐ 49 · Rust · AGPL-3.0 · 推送 2026-12-24 · [GitHub](https://github.com/HikaruEgashira/parsentry) · [官网](https://hikaruegashira.github.io/parsentry/) · 个人维护

**用形式化验证与 agent 对代码库做持续安全扫描**

Parsentry 是一个安全扫描工具，将声明（promises）转成可验证属性，对代码与系统做形式化检查（涉及 TLA+），通过 threat-model.json 中的 traceability checks 读取可信采集器写入的事实快照（R2/S3），按 JSON Pointer 与 max_age 规则核验操作证据，输出 verify.json 记录评估的字节与 SHA-256。使用方式是向编码 agent 粘贴 SKILL.md 指令进行部署与常驻扫描，支持 --no-agent 模式与 counterexample/trace/discovery/sessions 等视图，许可证为 AGPL-3.0。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `viral` | AGPL-3.0 |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 声明转为属性，代码本身也被规格化并可验证
- 可选独立采集器将认证快照存入私有 R2/S3，扫描器核验事实而非自行评估控制
- check 支持 snapshot/run 等类型，含 max_age 时效与 SHA-256 证据记录
- 通过 SKILL.md 在编码 agent 中安装并常驻自动探索

## 适用场景

- 对仓库中的安全要求做持续验证与扫描
- 核验运维证据（如审批门控）是否在有效期内
- 在本地机器上以 agent 自动发现并报告扫描候选

## 场景标签

`网络安全` · 领域:学习与行业

## 证据(README 行号)

> L13: Open your coding agent and paste:
> L55: - Promises become properties
> L59: - It improves itself

## 星数曲线

```mermaid
xychart-beta
    title "HikaruEgashira/parsentry 星数(近 2 点)"
    x-axis ["2026-11-27", "2026-12-26"]
    y-axis "stars" 48 --> 50
    line [49, 49]
```

2026-11-27 49 → 2026-12-26 49（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-22 · 置信度 mid · 依据 README sha `148353861fbd` · [字段定义](../../DATASET.md)*
