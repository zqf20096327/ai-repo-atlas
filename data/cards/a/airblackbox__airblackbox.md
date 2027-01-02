# airblackbox/airblackbox

⭐ 25 · Python · Apache-2.0 · 推送 2026-12-31 · [GitHub](https://github.com/airblackbox/airblackbox) · [官网](https://airblackbox.ai) · 个人维护

**给 AI agent 项目提供防篡改记录与 EU AI Act 合规扫描**

以 Python 包和 CLI 提供四类功能：Record 将 agent 每个动作写入哈希链并导出可独立验证的签名文件；Scan 对代码做 50+ 条检查（约 40 条覆盖 EU AI Act 第 9/10/11/12/14/15 条，其余覆盖 GDPR 与美国州 AI 法案）；Enforce 在动作执行前按策略允许/禁止/请求人工确认；Inventory 输出 CycloneDX/SPDX 的 AI 资产清单。全部扫描与签名在本机完成，导出时仅向时间戳服务发送哈希，遥测可用环境变量关闭。README 明确声明这不是认证的合规测试。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 防篡改哈希链记录，导出 .air-evidence 签名文件可由他人离线核验
- 50+ 条检查覆盖 EU AI Act Articles 9-12、14-15 及 GDPR、美国州 AI 法案
- 提供 LangChain、CrewAI、AutoGen、OpenAI、Claude Agent SDK 等 7 个框架的记录钩子
- 支持 Python/TypeScript 扫描与记录，其他语言经 gateway 接入

## 适用场景

- 在 CI 中对 AI agent 项目做合规缺口扫描并以退出码控制流水线
- 记录 agent 的动作历史并导出签名文件供第三方核验
- 在动作执行前按策略拦截或要求人工审批
- 盘点项目中使用的模型、工具与 AI 依赖包

## 场景标签

`LLM 可观测性` · 领域:评测与运维

## 证据(README 行号)

> L11: It also scans your code for EU AI Act gaps, and can stop an action before it runs. Everything runs on your machine.
> L41: |**Scan**|Gaps against the EU AI Act, GDPR and US state AI laws, with fix hints|`air-blackbox comply --scan . -v`|
> L83: There are hooks for LangChain, CrewAI, OpenAI, Claude Agent SDK, AutoGen, Google ADK and Haystack. Agents that shar

## 星数曲线

```mermaid
xychart-beta
    title "airblackbox/airblackbox 星数(近 2 点)"
    x-axis ["2026-12-04", "2027-01-02"]
    y-axis "stars" 24 --> 26
    line [25, 25]
```

2026-12-04 25 → 2027-01-02 25（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-28 · 置信度 high · 依据 README sha `056c7d23977b` · [字段定义](../../DATASET.md)*
