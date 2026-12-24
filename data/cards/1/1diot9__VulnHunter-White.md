# 1diot9/VulnHunter-White

⭐ 45 · Python · Apache-2.0 · 推送 2026-12-19 · [GitHub](https://github.com/1diot9/VulnHunter-White) · 个人维护 · 中文 README

**面向安全研究员的白盒漏洞挖掘 Agent，产出报告与 PoC**

通过导入 GitHub 仓库或源码 zip，自动执行侦察、白盒挖掘、独立复核与报告输出的 LLM 审计平台。工作流含四条挖掘路径（启发式、Semgrep 快速扫描、历史漏洞绕过、无约束扫描）、事实-意图攻击面梳理、按需反编译与攻击链串联；验证方式分静态复核、靶场动态取证与沙箱 harness 局部验证三层，可选 FOFA 互联网复测。产出中文漏洞报告、PoC、Advisory 与 CVE JSON。提供 Web 界面，模型通过 OpenAI/Anthropic 兼容协议配置，项目可设最大 LLM 费用上限。仅用于有权测试的项目。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 四条挖掘路径：启发式 source→sink、Semgrep 快扫、历史漏洞绕过、固定 Worker 无约束扫描
- Miner 提交候选、Reviewer 独立确认/判误报的分层验证机制
- 可选靶场动态、沙箱局部验证、FOFA 互联网复测与攻击链串联
- 输出中文漏洞报告、PoC、Advisory 与 CVE JSON

## 适用场景

- 对自有或授权的 Web 应用/组件库仓库做白盒漏洞审计
- 在赏金测试中批量产出可提交的 PoC 与 Advisory
- 用靶场和沙箱 harness 对候选漏洞做动态取证复现
- 通过 FOFA 复测确认漏洞在互联网同款目标上的可利用性

## 场景标签

`网络安全` `代码审查` · 领域:编码与开发

## 证据(README 行号)

> L7: 导入 GitHub 仓库或源码 zip，自动完成侦察、白盒挖掘、审核与报告输出。支持 Web 应用、组件库与混合仓库，产出中文漏洞报告、PoC、Advisory 和 CVE JSON。
> L170:   → 挖掘：启发式 / 快速扫描 / 历史漏洞绕过 / 无约束扫描（开启动态验证时同步取证）
> L173:   → 漏洞报告、PoC、Advisory、CVE JSON

## 星数曲线

```mermaid
xychart-beta
    title "1diot9/VulnHunter-White 星数(近 9 点)"
    x-axis ["2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-12-03", "2026-12-05", "2026-12-10", "2026-12-13", "2026-12-24"]
    y-axis "stars" 35 --> 46
    line [36, 37, 39, 40, 41, 42, 44, 45, 45]
```

2026-11-25 36 → 2026-12-24 45（+9）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-20 · 置信度 high · 依据 README sha `2ea6ec6b39c4` · [字段定义](../../DATASET.md)*
